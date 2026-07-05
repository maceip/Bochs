# Security Audit: Bochs USB Mass Storage / SCSI Layer

**Files Audited:**
- `bochs/iodev/usb/usb_msd.cc`
- `bochs/iodev/usb/scsi_device.cc`
- `bochs/iodev/usb/usb_uasp.cc` (supporting context)
- `bochs/iodev/usb/scsi_device.h`
- `bochs/iodev/usb/usb_msd.h`

**Threat Model:** A malicious guest VM crafting USB Bulk-Only Transport (BOT) Command Block Wrappers (CBWs) or UASP Information Units to exploit the emulator's host-side parsing, potentially achieving host memory corruption, information disclosure, or denial of service.

---

## CRITICAL Findings

### 1. UASP Command Path: Out-of-Bounds Array Access via Guest-Controlled Tag

**File:** `usb_uasp.cc`, line 355-356  
**Severity:** CRITICAL (host memory corruption)

```cpp
const int index = (get_speed() == USB_SPEED_HIGH) ? 0 : bx_bswap16(hdr->tag);
UASPRequest *req = &s.uasp_request[index];
```

The `hdr->tag` field comes directly from guest-supplied packet data (`p->data`). For USB Super-speed devices, `index` can be any value from 0 to 65535 after the byte-swap. The `uasp_request` array is declared as:

```cpp
// usb_msd.h line 121
UASPRequest uasp_request[UASP_MAX_STREAMS_N + 1]; // = 65 entries
```

**No bounds check is performed before the array access.** Any tag value that byte-swaps to > 64 causes an out-of-bounds read/write on the host heap. The subsequent code at lines 363-398 writes to multiple fields of the out-of-bounds `req` pointer (`req->mode`, `req->tag`, `req->data_len`, `req->lun`), giving a guest full write-what-where capability relative to the `usb_msd_device_c` object.

**Attack Path:**
1. Guest configures UASP alt-interface on a Super-speed USB device
2. Guest sends a command IU on the command pipe with `tag = 0xFFFF` (or any value > 64 after bswap)
3. Host writes attacker-controlled data past the array boundary into adjacent heap memory

**Note:** The data pipe handlers (`uasp_handle_data`, lines 158 and 172) DO validate the stream index:
```cpp
if ((index < 0) || (index > UASP_MAX_STREAMS_N))
    goto fail;
```
But the command pipe path in `uasp_do_command` lacks this check.

---

### 2. CBW `cmd_len` Field Not Validated Before SCSI Dispatch

**File:** `usb_msd.cc`, line 1087  
**Severity:** MEDIUM (spec violation, defense-in-depth failure)

```cpp
s.scsi_dev->scsi_send_command(s.tag, cbw.cmd, cbw.cmd_len, cbw.lun, d.async_mode);
```

The `cbw.cmd_len` byte from the guest CBW (valid range per USB BOT spec: 1-16) is passed directly to the SCSI layer without validation. The `cbw.cmd` buffer is exactly 16 bytes (line 82).

In `scsi_send_command` (scsi_device.cc line 554), with `SCSI_STRICT_CDB = 0` (default), a mismatched `cmd_len` only produces a warning and execution continues. While the actual CDB byte accesses in `scsi_send_command` are bounded by opcode-group parsing (max index 13, always within the 16-byte buffer), the missing validation violates defense-in-depth:

- `cmd_len = 0` is passed to the SCSI layer, which logs it and proceeds with whatever opcode is in buf[0]
- Future code changes that trust `cmd_len` for buffer operations would be immediately exploitable

**Fix:** Add `if (cbw.cmd_len < 1 || cbw.cmd_len > 16) goto fail;` before line 1087.

---

## HIGH Findings

### 3. READ/WRITE Commands: Missing LBA + Sector Count Overflow Check

**File:** `scsi_device.cc`, lines 1084-1098 (READ), lines 1099-1112 (WRITE)  
**Severity:** HIGH (read past disk image end, potential host info leak)

```cpp
case 0x08:
case 0x28:
case 0x88:
    if (lba > max_lba)        // <-- only checks start LBA
        goto illegal_lba;
    r->sector = lba;
    r->sector_count = len;    // <-- len not checked against remaining capacity
```

The code validates that `lba <= max_lba` but does NOT check `lba + len - 1 <= max_lba`. A guest can issue:
- `lba = max_lba` (passes the check)
- `sector_count = 256` (a large transfer)

In `seek_complete` (line 1791-1823), the read loop proceeds:
```cpp
n = r->sector_count;
if (n > (Bit32u) (SCSI_DMA_BUF_SIZE / block_size))
    n = SCSI_DMA_BUF_SIZE / block_size;
// ...
ret = (int) hdimage->read((bx_ptr_t) (r->dma_buf + (i * block_size)), block_size);
```

The DMA buffer won't overflow (n is capped), but `hdimage->read()` will attempt to read sectors beyond the image file's end. Depending on the image backend:
- **flat image:** `read()` past EOF may return uninitialized host memory from the read buffer
- **other backends:** could return stale data or trigger undefined behavior

**Attack Path:** Guest issues READ(16) with `lba = max_lba, sector_count = SCSI_DMA_BUF_SIZE/block_size`. The host reads from past the end of the image file. Data returned to guest could contain host memory contents.

---

### 4. Integer Overflow in Transfer Length Calculation

**File:** `scsi_device.cc`, line 1390  
**Severity:** HIGH (integer overflow, state machine confusion)

```cpp
len = r->sector_count * block_size + r->buf_len;
```

- `r->sector_count`: Bit32u, up to 0xFFFFFFFF (from 16-byte or 12-byte CDB)
- `block_size`: int (512, 1024, 2048, or 4096)
- `len`: Bit32s (signed 32-bit)

For READ(16) with `sector_count = 0x00800001` and `block_size = 512`:
- `0x00800001 * 512 = 0x100000200` → truncated to 0x00000200 (Bit32s = 512)

This causes the returned transfer length to dramatically underreport the actual data the SCSI device will attempt to provide. While the BBB path discards this return value, it represents a logic error that could cause:
- UASP `data_len` mismatches leading to incomplete transfers or hangs
- Future code relying on this value for buffer allocation

---

### 5. `read_toc()` Called Without Output Buffer Size Limit

**File:** `scsi_device.cc`, line 1127  
**Severity:** HIGH (potential heap buffer overflow, depends on cdrom implementation)

```cpp
cdrom->read_toc(outbuf, &toclen, msf, start_track, format);
if (toclen > 0) {
    if (len > toclen)
        len = toclen;
    r->buf_len = len;
}
```

The `read_toc()` function receives `outbuf` (the 131072-byte DMA buffer) but no maximum size parameter. It writes TOC data and reports the length via `toclen`. The truncation to `len` on line 1129-1130 only limits what's _reported_ as the transfer size — the data has already been written to the buffer.

If the cdrom backend's `read_toc()` implementation does not internally limit output to `SCSI_DMA_BUF_SIZE`, a crafted CD-ROM image with an extreme TOC could overflow the buffer. While physical CD-ROMs are limited to 99 tracks (~804 bytes for full TOC), a virtual image parser might not enforce this limit.

---

## MEDIUM Findings

### 6. Mode Sense: Unbounded Output Pointer Advancement

**File:** `scsi_device.cc`, lines 841-853  
**Severity:** MEDIUM (latent buffer overflow, currently safe)

```cpp
if (page_code == SENSE_RETURN_ALL) {
    for (Bit8u i=0; i<SENSE_RETURN_ALL; i++) {
        p += scsi_do_modepage(p, pc, sub_page, i);
    }
}
```

The pointer `p` starts at `outbuf` (DMA buffer, 131072 bytes) and advances through it as mode pages are written. **There is no bounds check** verifying that `p` remains within `outbuf + SCSI_DMA_BUF_SIZE`.

Currently safe because the total of all implemented mode pages is ~200 bytes. However:
- The pattern invites future buffer overflows when new mode pages are added
- A code change adding a variable-length mode page (e.g., copying strings or dynamic data) could immediately overflow

**Recommendation:** Add a running bounds check: `if ((p - outbuf) + page_size > SCSI_DMA_BUF_SIZE) break;`

---

### 7. Guest-Controlled `data_len` Without Cross-Validation

**File:** `usb_msd.cc`, line 1076  
**Severity:** MEDIUM (state machine confusion, potential DoS)

```cpp
s.data_len = dtoh32(cbw.data_len);
if (s.data_len == 0) {
    s.mode = USB_MSDM_CSW;
} else if (cbw.flags & 0x80) {
    s.mode = USB_MSDM_DATAIN;
} else {
    s.mode = USB_MSDM_DATAOUT;
}
```

The CBW `data_len` (expected transfer length) is used to set the state machine mode independently of the actual SCSI command's transfer direction and size. A guest can:

1. **Direction mismatch:** Set `data_len > 0` and `flags = 0x80` (DATAIN) but send a WRITE command. The MSD enters DATAIN mode while SCSI expects DATAOUT, causing a deadlock in the state machine.

2. **Zero data_len with data command:** Set `data_len = 0` for a READ command. The MSD immediately enters CSW mode, but SCSI prepares data. The SCSI completion callback fires with data ready but no pending USB packet, which is handled but represents unnecessary complexity and potential for bugs.

---

### 8. DMA Buffer Reuse Without Clearing (Information Leak Vector)

**File:** `scsi_device.cc`, lines 178-199  
**Severity:** LOW-MEDIUM (information leak between commands)

```cpp
SCSIRequest* scsi_device_t::scsi_new_request(Bit32u tag)
{
    SCSIRequest *r;
    if (free_requests) {
        r = free_requests;        // Reuses existing buffer
        free_requests = r->next;
    } else {
        r = new SCSIRequest;
        r->dma_buf = new Bit8u[SCSI_DMA_BUF_SIZE];
    }
    r->tag = tag;
    r->sector_count = 0;
    // ... other fields reset, but dma_buf content is NOT cleared
```

The 131072-byte `dma_buf` is never zeroed between uses. While `r->buf_len` correctly bounds what's returned to the guest, this means:
- Commands that write less than `SCSI_DMA_BUF_SIZE` leave stale data from previous operations
- If any code path miscalculates `buf_len`, stale data from a different SCSI context could leak

Currently, the `buf_len` capping at line 1382 prevents direct leakage. However, this is a defense-in-depth gap.

---

## LOW Findings

### 9. No Command Allowlist in MSD Layer

**File:** `usb_msd.cc`, line 1087  
**Severity:** LOW

The BBB path dispatches any opcode to the SCSI layer without filtering. While the SCSI layer handles unknown commands gracefully (returning SENSE_ILLEGAL_REQUEST), a proper mass storage device should only accept commands appropriate to its device type. This increases attack surface for any future SCSI command handler bugs.

### 10. `SCSI_STRICT_CDB = 0` Default Weakens Input Validation

**File:** `scsi_device.h`, line 46  
**Severity:** LOW

```cpp
#define SCSI_STRICT_CDB  0
```

With this disabled, CDB length mismatches are logged but not rejected (line 554-560). This accommodates broken guest drivers (e.g., Windows sending 12-byte CDBs for 6-byte commands) but also allows malformed commands through without error.

---

## Summary Table

| # | Finding | File:Line | Severity | Type |
|---|---------|-----------|----------|------|
| 1 | UASP OOB array access via guest tag | usb_uasp.cc:355 | CRITICAL | Memory Corruption |
| 2 | CBW cmd_len not validated | usb_msd.cc:1087 | MEDIUM | Defense-in-Depth |
| 3 | LBA+count overflow not checked | scsi_device.cc:1090 | HIGH | Info Leak / OOB Read |
| 4 | Integer overflow in transfer length | scsi_device.cc:1390 | HIGH | Integer Overflow |
| 5 | read_toc unbounded write | scsi_device.cc:1127 | HIGH | Potential Heap Overflow |
| 6 | Mode Sense unbounded pointer | scsi_device.cc:841 | MEDIUM | Latent Overflow |
| 7 | data_len not cross-validated | usb_msd.cc:1076 | MEDIUM | State Confusion |
| 8 | DMA buffer reuse without clear | scsi_device.cc:183 | LOW-MEDIUM | Info Leak |
| 9 | No command allowlist | usb_msd.cc:1087 | LOW | Attack Surface |
| 10 | SCSI_STRICT_CDB disabled | scsi_device.h:46 | LOW | Weak Validation |

---

## Recommended Mitigations

### Immediate (CRITICAL/HIGH):

1. **UASP bounds check** — Add index validation in `uasp_do_command()`:
   ```cpp
   const int index = (get_speed() == USB_SPEED_HIGH) ? 0 : bx_bswap16(hdr->tag);
   if (index < 0 || index > UASP_MAX_STREAMS_N) {
       d.stall = 1;
       return USB_RET_STALL;
   }
   ```

2. **CBW cmd_len validation** — Before SCSI dispatch:
   ```cpp
   if (cbw.cmd_len < 1 || cbw.cmd_len > 16) {
       BX_ERROR(("bad CBW cmd_len (%d)", cbw.cmd_len));
       goto fail;
   }
   ```

3. **LBA range check** — Validate full range:
   ```cpp
   if (lba > max_lba || (len > 0 && (lba + len - 1) > max_lba))
       goto illegal_lba;
   ```

4. **Transfer length overflow** — Use 64-bit arithmetic:
   ```cpp
   Bit64s total_len = (Bit64s)r->sector_count * block_size + r->buf_len;
   len = (total_len > 0x7FFFFFFF) ? 0x7FFFFFFF : (Bit32s)total_len;
   ```

5. **read_toc buffer limit** — Add explicit size check or pass buffer size to read_toc.

### Short-term (MEDIUM):

6. Add bounds checking in Mode Sense page iteration
7. Clear DMA buffer on allocation/reuse: `memset(r->dma_buf, 0, SCSI_DMA_BUF_SIZE);`
8. Cross-validate CBW data_len against SCSI command expected transfer direction/size
