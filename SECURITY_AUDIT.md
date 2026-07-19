# Security Audit Report: Bochs x86 Emulator — Guest-to-Host Attack Surface

**Audited Components:**
1. UHCI USB Host Controller (`iodev/usb/uhci_core.cc`, `uhci_core.h`)
2. SCSI Device Layer (`iodev/usb/scsi_device.cc`, `scsi_device.h`)
3. Sound Blaster 16 (`iodev/sound/sb16.cc`, `sb16.h`)

**Threat Model:** A malicious guest VM attempts to exploit the emulator to achieve code execution, information disclosure, or denial of service on the host.

---

## Finding 1: SCSI READ/WRITE Missing End-of-Disk Bounds Check

**Severity: HIGH**
**File:** `iodev/usb/scsi_device.cc`, lines 1084–1098 and 1099–1112
**CWE:** CWE-125 (Out-of-bounds Read), CWE-787 (Out-of-bounds Write)

### Vulnerable Code

```c
// READ commands (0x08, 0x28, 0x88) — line 1090
if (lba > max_lba)
    goto illegal_lba;
r->sector = lba;
r->sector_count = len;  // <-- no validation of lba + len

// WRITE commands (0x0a, 0x2a, 0x8a) — line 1103
if (lba > max_lba)
    goto illegal_lba;
r->sector = lba;
r->sector_count = len;  // <-- same issue
```

### Attack Path

1. Guest sends SCSI READ(10) with `lba = max_lba` and `transfer_length = 65535` (maximum for a 10-byte CDB).
2. The check `lba > max_lba` passes because `lba == max_lba`.
3. In `seek_complete()` (line 1783), the code reads up to `SCSI_DMA_BUF_SIZE / block_size` sectors (256 sectors for 512-byte blocks) starting at `max_lba`.
4. `hdimage->lseek(r->sector * block_size, SEEK_SET)` seeks to the end of the logical disk.
5. `hdimage->read()` reads blocks beyond the end of the logical disk. If the backing image file is larger than the logical disk size, or if the image implementation reads from adjacent host heap memory on error, data is leaked to the guest.
6. For WRITE commands, the guest can write data beyond the logical end of the disk image, potentially corrupting host filesystem data in sparse/growing image formats.

### Impact

- **Information Disclosure:** Guest reads host-side data beyond the disk image boundary.
- **Data Corruption:** Guest writes beyond logical disk boundary in growable image formats.
- The in-buffer DMA overflow is prevented by the `SCSI_DMA_BUF_SIZE` clamp at line 1792–1793, so this is not a heap overflow in the emulator's address space.

### Recommended Fix

```c
if (lba > max_lba)
    goto illegal_lba;
if ((lba + len - 1) > max_lba)  // also validate end of transfer
    goto illegal_lba;
```

---

## Finding 2: SCSI Integer Overflow in Transfer Size Calculation

**Severity: MEDIUM**
**File:** `iodev/usb/scsi_device.cc`, line 1390
**CWE:** CWE-190 (Integer Overflow)

### Vulnerable Code

```c
len = r->sector_count * block_size + r->buf_len;
```

### Attack Path

1. Guest issues a SCSI READ(16) or READ(12) command with a very large transfer length (up to 2^32 − 1 sectors for 12-byte CDB).
2. `r->sector_count` is `Bit32u`, `block_size` is `int` (512 or 2048). The multiplication overflows 32-bit arithmetic.
3. `len` is `Bit32s` (signed). The overflow produces a negative or incorrect value.
4. Line 1392: `return -len` for write commands would return a positive value with the wrong magnitude.
5. Line 1396: `return len` for read commands could return a negative value where a positive transfer size is expected.

### Impact

- Incorrect transfer sizes reported to the USB mass storage layer, leading to protocol confusion, potential data corruption, or denial of service. The actual memory operations in `seek_complete()` are independently bounded by `SCSI_DMA_BUF_SIZE`, so this does not directly cause a buffer overflow in the emulator.

### Recommended Fix

Use 64-bit arithmetic:

```c
Bit64s len64 = (Bit64s)r->sector_count * block_size + r->buf_len;
```

---

## Finding 3: SCSI `restore_requests()` Stack Buffer Overflow

**Severity: MEDIUM** (requires crafted snapshot file)
**File:** `iodev/usb/scsi_device.cc`, line 323
**CWE:** CWE-120 (Buffer Copy without Checking Size of Input)

### Vulnerable Code

```c
void scsi_device_t::restore_requests(const char *path)
{
    char line[512], pname[16], tmppath[BX_PATHNAME_LEN];
    // ...
    ptr = strtok(line, " ");
    // ...
    } else {
        strcpy(pname, ptr);  // line 323: unbounded copy into 16-byte buffer
    }
```

### Attack Path

1. An attacker crafts a malicious Bochs snapshot/restore file.
2. The file contains a SCSI request parameter name longer than 15 characters.
3. `strcpy(pname, ptr)` copies the oversized string into the 16-byte `pname` buffer on the stack.
4. This overwrites the return address and other stack variables.

### Impact

- **Code Execution:** Stack buffer overflow enables arbitrary code execution on the host, but only when loading a crafted snapshot file. Not directly triggerable from guest I/O.

### Recommended Fix

```c
strncpy(pname, ptr, sizeof(pname) - 1);
pname[sizeof(pname) - 1] = '\0';
```

---

## Finding 4: SCSI `restore_requests()` Heap Buffer Overflow via Unvalidated `buf_len`

**Severity: MEDIUM** (requires crafted snapshot file; mitigated by secondary bug)
**File:** `iodev/usb/scsi_device.cc`, lines 306–311, 345
**CWE:** CWE-122 (Heap-based Buffer Overflow)

### Vulnerable Code

```c
// Line 345: buf_len parsed from file, no upper-bound check
} else if (!strcmp(pname, "buf_len")) {
    r->buf_len = (int) value;  // value is attacker-controlled

// Lines 306-311: buf_len used as size for fread
if (r->buf_len > 0) {
    sprintf(tmppath, "%s.%u", path, reqid);
    fp2 = fopen(tmppath, "wb");  // BUG: should be "rb"
    if (fp2 != NULL) {
        fread(r->dma_buf, 1, (size_t)r->buf_len, fp2);  // heap overflow if buf_len > 131072
    }
    fclose(fp2);
}
```

### Attack Path

1. Attacker crafts a snapshot file with `buf_len = 1000000` (exceeding `SCSI_DMA_BUF_SIZE` = 131072).
2. On restore, `r->dma_buf` was allocated as 131072 bytes, but `fread` attempts to read 1,000,000 bytes.
3. **Mitigating factor:** The `fopen` call uses mode `"wb"` (write-binary) instead of `"rb"` (read-binary). The `fread` from a write-only stream returns 0 on most platforms, preventing the overflow. However, this behavior is implementation-defined.

### Impact

- Latent heap buffer overflow, currently mitigated by the wrong `fopen` mode. If the `fopen` mode is corrected to `"rb"`, this becomes exploitable via a crafted snapshot.

### Recommended Fix

Fix the `fopen` mode to `"rb"` **and** add bounds validation:

```c
if (r->buf_len > 0 && r->buf_len <= SCSI_DMA_BUF_SIZE) {
    fp2 = fopen(tmppath, "rb");
    // ...
}
```

---

## Finding 5: SCSI Mode Sense Missing Page Size in Return Value (Disk Caching Page)

**Severity: LOW** (data correctness bug)
**File:** `iodev/usb/scsi_device.cc`, lines 1582–1619
**CWE:** CWE-131 (Incorrect Calculation of Buffer Size)

### Vulnerable Code

```c
case PAGE_CACHING:
    if (type == SCSIDEV_TYPE_DISK) {
        size = scsi_do_modepage_hdr(p, sub_page, page_code, 18);
        p += size;
        // ... writes 18 bytes of page data to p[0]..p[17] ...
        // MISSING: size += 18;  <-- The page data size is not added to return value
    }
```

### Impact

When the guest requests Mode Sense with page code 0x3F (return all pages), the `p` pointer advances by only the header size (2 or 4 bytes) instead of header + 18. Subsequent pages overwrite the caching page data. This is a **data corruption bug** in the response, not a buffer overflow (all writes remain within the 131072-byte DMA buffer). A guest could use this to observe garbled mode page data.

---

## Finding 6: UHCI TD/QH Walk — Adequate Loop Protection (Informational)

**Severity: INFORMATIONAL (Not Vulnerable)**
**File:** `iodev/usb/uhci_core.cc`, lines 643–852

### Analysis

The UHCI frame processing in `uhci_timer()` has **three layers** of protection against guest-induced infinite loops:

1. **Iteration counter** (line 673/691): `count = USB_UHCI_LOOP_COUNT` (256). The main `while (count--)` loop runs at most 256 times.
2. **Queue deduplication stack** (lines 618–640): `uhci_add_queue()` tracks visited queue head addresses in a 256-entry stack. Revisiting a queue with no new TDs processed causes an immediate break.
3. **Bandwidth limit** (line 695): `bytes_processed >= hub.max_bandwidth` (1280 bytes). Processing stops once the USB 1.1 frame bandwidth limit is reached.

A malicious guest can construct circular TD/QH chains, but these three mechanisms ensure termination within bounded time per frame.

---

## Finding 7: UHCI Transfer Length Validation (Informational)

**Severity: INFORMATIONAL (Not Vulnerable)**
**File:** `iodev/usb/uhci_core.cc`, lines 909–1021

### Analysis

TD maxlen validation is correct:
- Line 911: `maxlen = (td->dword2 >> 21)` — guest-controlled 11-bit field.
- Line 930: Rejects illegal range `0x500–0x7FE`.
- Line 957–958: `maxlen++; maxlen &= 0x7FF` — maximum effective transfer is 1280 bytes.
- Line 965: Packet buffer is allocated to exactly `maxlen` bytes via `create_async_packet()` → `usb_packet_init()` → `new Bit8u[size]`.
- Line 1001: Return data clamped: `if (len > maxlen) { len = maxlen; }`.

No buffer overflow is possible through TD length manipulation.

---

## Finding 8: UHCI I/O Port Register Bounds (Informational)

**Severity: INFORMATIONAL (Not Vulnerable)**
**File:** `iodev/usb/uhci_core.cc`, lines 275–598

### Analysis

Port register accesses are properly bounded:
- Read handler (line 336–337): `port = (offset & 0x0F) >> 1; if (port < USB_UHCI_PORTS)` — yields 0 or 1, checked against `USB_UHCI_PORTS` (2).
- Write handler (line 527–528): Same calculation with additional `io_len == 2` check.
- Unknown offsets fall through to `default:` which logs an error and returns a safe value.

---

## Finding 9: SB16 Mixer Register Index Bounds (Informational)

**Severity: INFORMATIONAL (Not Vulnerable)**
**File:** `iodev/sound/sb16.cc`, lines 1670–1847

### Analysis

- `MIXER.regindex` is `Bit8u` (range 0–255).
- `MIXER.reg` has `BX_SB16_MIX_REG` (256) entries.
- `mixer_writeregister()` (line 1844–1847): `MIXER.regindex = value;` — stores guest value as `Bit8u`.
- `mixer_writedata()` and `mixer_readdata()` access `MIXER.reg[MIXER.regindex]` — always in bounds.
- `mixer_writedata()` has a `default: return;` that ignores writes to unhandled registers.

No out-of-bounds access is possible.

---

## Finding 10: SB16 DMA Chunk Buffer Bounds (Informational)

**Severity: INFORMATIONAL (Not Vulnerable)**
**File:** `iodev/sound/sb16.cc`, lines 1260–1371, 1507–1527

### Analysis

- `DSP.dma.chunk` is allocated as `BX_SOUNDLOW_WAVEPACKETSIZE` (19200) bytes (line 309).
- `dsp_getsamplebyte()` (line 1509): Checks `chunkindex < chunkcount` before writing.
- `chunkcount` is clamped to `BX_SOUNDLOW_WAVEPACKETSIZE` at line 1349–1351.
- `dsp_putsamplebyte()` (line 1519): Reads `chunk[chunkindex++]` then resets if `chunkindex >= chunkcount`. When `chunkcount` is 0, the read at index 0 is valid and the index resets immediately.
- DMA transfer count (`DSP.dma.count`) is `Bit16u`; underflow to `0xFFFF` is intentionally used as the termination sentinel.

No buffer overflow through DMA operations.

---

## Finding 11: SB16 CSP Register Write — Value Source Bug

**Severity: LOW** (functional bug, not exploitable)
**File:** `iodev/sound/sb16.cc`, lines 855–858

### Vulnerable Code

```c
case 0x0e:
    DSP_B.datain.get(&index);
    DSP_B.datain.get(&value8);
    BX_SB16_THIS csp_reg[index] = value;  // should be value8
```

### Analysis

The code writes `value` (the `Bit32u` parameter to `dsp_datawrite()`, which is the last byte written to the DSP data port) instead of `value8` (the byte read from the command argument buffer). In practice, when the second argument byte completes the command, `value` and `value8` are the same byte (the last argument to the command), so the behavior is correct despite the wrong variable name. The `csp_reg` array has 256 entries and `index` is `Bit8u`, so no out-of-bounds access occurs.

---

## Finding 12: SB16 File Path Handling

**Severity: LOW** (host configuration issue, not guest-exploitable)
**File:** `iodev/sound/sb16.cc`, lines 1337, 2469–2470, 2900

### Analysis

Wave output (`wavefile`), MIDI output (`midifile`), and log file (`log`) paths are opened using host-configurable parameters. These paths can be changed at runtime through the Bochs configuration UI (`sb16_param_string_handler`). However:

- No guest I/O port write can modify these paths. The emulator port (`emul_write`) at `BX_SB16_IOMPU + 0x03` supports closing outputs (command 6) but cannot set new file paths.
- Path manipulation requires access to the Bochs runtime configuration interface, which is a host-side operation.

**Not exploitable from the guest.**

---

## Summary Table

| # | Component | Finding | Severity | Guest Exploitable? |
|---|-----------|---------|----------|-------------------|
| 1 | SCSI | Missing LBA+length bounds check on READ/WRITE | **HIGH** | **Yes** |
| 2 | SCSI | Integer overflow in transfer size calculation | **MEDIUM** | **Yes** |
| 3 | SCSI | Stack overflow in `restore_requests()` | **MEDIUM** | No (snapshot) |
| 4 | SCSI | Heap overflow in `restore_requests()` buf_len | **MEDIUM** | No (snapshot) |
| 5 | SCSI | Missing `size += 18` in disk caching mode page | **LOW** | Yes (data bug) |
| 6 | UHCI | Loop protection adequacy | Info | N/A |
| 7 | UHCI | Transfer length validation | Info | N/A |
| 8 | UHCI | Port register bounds | Info | N/A |
| 9 | SB16 | Mixer register bounds | Info | N/A |
| 10 | SB16 | DMA chunk buffer bounds | Info | N/A |
| 11 | SB16 | CSP register write value source | **LOW** | Not exploitable |
| 12 | SB16 | File path handling | **LOW** | No |
