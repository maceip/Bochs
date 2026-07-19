# Bochs x86 Emulator Security Audit Report

**Date:** 2026-07-19
**Scope:** Guest-to-host attack surface in Serial, PCI IDE BM-DMA, Floppy, and I/O APIC device emulation

---

## 1. PCI IDE BM-DMA (`pci_ide.cc`) - CRITICAL

### VULN-1: Heap buffer overflow via unchecked PRD size (CRITICAL)

**File:** `pci_ide.cc`, lines 271-299 (timer function)

**Description:** When the BM-DMA timer fires, it reads a PRD entry from guest physical memory. The `size` field of the PRD is guest-controlled. The DMA buffer is allocated at 0x20000 (128KB) bytes (line 103-104), but the PRD `size` is used without any check that accumulated data fits within this buffer.

```c
// Line 271-273: PRD entry read from guest memory (guest-controlled)
DEV_MEM_READ_PHYSICAL(BX_PIDE_THIS s.bmdma[channel].prd_current, 4, (Bit8u *)&prd.addr);
DEV_MEM_READ_PHYSICAL(BX_PIDE_THIS s.bmdma[channel].prd_current+4, 4, (Bit8u *)&prd.size);
size = prd.size & 0xfffe;  // up to 0xfffe (65534) bytes

// Line 298-299: WRITE DMA path - copies 'size' bytes into buffer with no bounds check
DEV_MEM_READ_PHYSICAL_DMA(prd.addr, size, BX_PIDE_THIS s.bmdma[channel].buffer_top);
BX_PIDE_THIS s.bmdma[channel].buffer_top += size;
```

**Attack Path:**
1. Guest writes a DTP (Descriptor Table Pointer) pointing to a crafted PRD table in guest memory.
2. Each PRD entry specifies a size up to 64KB. The EOT bit (bit 31) is clear, so the engine walks to the next PRD.
3. After processing each PRD, `buffer_top` is advanced by `size`. The buffer reset logic at lines 320-326 only runs between PRDs, but it only compacts already-consumed data - it does NOT check whether the next PRD's `size` will overflow the 128KB buffer.
4. In the WRITE DMA path (guest-to-disk, `cmd_rwcon == 0`), `DEV_MEM_READ_PHYSICAL_DMA` at line 298 copies `size` bytes directly to `buffer_top` which can point past the end of the 128KB heap allocation.
5. In the READ DMA path (disk-to-guest, `cmd_rwcon == 1`), `DEV_hd_bmdma_read_sector` at line 282-283 advances `buffer_top` by `sector_size` bytes without bounds checking against the 128KB buffer.

**Severity:** CRITICAL - Heap buffer overflow. A malicious guest can overwrite host heap memory with controlled data, potentially achieving code execution on the host.

**Proof of concept sketch:**
- Guest creates a PRD chain where the first PRD has `size = 0x10000` (64KB), EOT=0.
- The compaction at line 321-326 copies 0 bytes (all consumed), resets pointers.
- Next PRD also `size = 0x10000`, again consumed and compacted.
- Continue until 2+ PRDs are queued before sectors are fully consumed by the HD subsystem, causing `buffer_top` to exceed `buffer + 0x20000`.

### VULN-2: Unlimited PRD chain walking (MEDIUM)

**File:** `pci_ide.cc`, lines 314-336

**Description:** There is no limit on the number of PRDs walked. The code increments `prd_current` by 8 for each entry (line 328) and reads the next PRD without any counter or maximum. A guest can create an extremely long PRD chain, causing the host to spend unbounded CPU time in the timer handler, resulting in a denial of service.

**Severity:** MEDIUM - Host denial of service.

### VULN-3: No validation of `prd_current` address (MEDIUM)

**File:** `pci_ide.cc`, lines 271-272, 329-330

**Description:** The `prd_current` pointer starts from the guest-controlled `dtpr` register (line 409) and is incremented by 8 on each PRD iteration (line 328). There is no validation that `prd_current` stays within a reasonable range or wraps correctly. While `DEV_MEM_READ_PHYSICAL` likely handles this via the memory subsystem, if the address wraps to MMIO regions, it could trigger unintended side effects.

**Severity:** MEDIUM - Potential for unintended MMIO access from DMA engine.

---

## 2. Serial UART (`serial.cc`, `serial.h`) - MEDIUM

### VULN-4: TX FIFO overflow - missing bounds check (MEDIUM)

**File:** `serial.cc`, line 1052

**Description:** When `thr_empty` is true, FIFO is enabled, and not in loopback, the code writes to `tx_fifo` at index `tx_fifo_end` and then increments it:

```c
// Line 1052
BX_SER_THIS s[port].tx_fifo[BX_SER_THIS s[port].tx_fifo_end++] = value;
```

This path (lines 1049-1055) does NOT check if `tx_fifo_end < 16` before writing. While the `else` branch at line 1084-1089 does check `tx_fifo_end < 16`, this initial write path when `thr_empty` is true has no guard. If `tx_fifo_end` is already 16 (e.g., due to a race or state corruption), this writes one byte past the 16-byte `tx_fifo[16]` array in the `bx_serial_t` struct.

However, `tx_fifo_end` is a `Bit8u` (0-255), and the FIFO is only 16 bytes. The path requires `thr_empty == true` AND `fifo_cntl.enable == true` AND `!local_loopback`, which in normal operation means `tx_fifo_end` should be 0 when `thr_empty` is set. But the states are not atomically managed.

**Severity:** LOW to MEDIUM - Limited out-of-bounds write within the `bx_serial_t` struct. The adjacent field `divisor_lsb` would be overwritten, not host memory corruption.

### VULN-5: Mouse buffer overflow - no bounds check on num_elements (MEDIUM)

**File:** `serial.cc`, lines 1793-1799

**Description:** In `update_mouse_data()`, mouse data bytes are enqueued into `mouse_internal_buffer` without checking whether `num_elements` has reached `BX_MOUSE_BUFF_SIZE` (48):

```c
// Lines 1794-1798
for (int i = 0; i < bytes; i++) {
    tail = (head + num_elements) % BX_MOUSE_BUFF_SIZE;
    mouse_internal_buffer.buffer[tail] = mouse_data[i];
    mouse_internal_buffer.num_elements++;
}
```

If `num_elements` exceeds `BX_MOUSE_BUFF_SIZE`, the modular arithmetic wraps `tail` but `num_elements` keeps incrementing. This causes the circular buffer to overwrite earlier entries (data corruption, not a memory safety issue per se), but `num_elements` will grow unbounded as an `int`, eventually wrapping. The keyboard.cc equivalent (line 830, 848) properly checks the buffer limit.

**Severity:** LOW - No memory corruption possible due to modular indexing, but logical buffer overflow can cause incorrect mouse behavior. Not exploitable for guest-to-host escape.

### VULN-6: Socket data processed without rate limiting (LOW)

**File:** `serial.cc`, lines 1576-1596

**Description:** In socket mode, `rx_timer()` reads one byte at a time from the socket via `recv()`. The data flows through `rx_fifo_enq()` which properly bounds the FIFO at 16 entries (line 1411 checks `rx_fifo_end == 16`). Overflow results in an overrun error flag, not memory corruption. The FIFO buffers (`rx_fifo[16]`, `tx_fifo[16]`) are correctly bounded.

**Severity:** LOW - No buffer overflow. The FIFO handling is correctly bounded.

### VULN-7: No path validation for file/pipe modes (INFORMATIONAL)

**File:** `serial.cc`, lines 389-401, 538-582

**Description:** File and pipe paths come from the configuration file (`dev` parameter from `bx_param_filename_c`). These are set at init time by the host user, not by the guest. The guest cannot influence the file path at runtime. The `serial_file_param_handler` (line 1803) can change the output file at runtime, but this is through the Bochs runtime configuration UI, not guest-accessible.

**Severity:** INFORMATIONAL - Not a guest-to-host vulnerability. Configuration is host-controlled.

---

## 3. Floppy Disk Controller (`floppy.cc`) - LOW to MEDIUM

### VULN-8: Sector/cylinder values used after partial validation (LOW)

**File:** `floppy.cc`, lines 1415-1429, 1643-1657

**Description:** In `floppy_command()` for read/write operations, cylinder and sector are validated:

```c
// Lines 1415-1416
if ((cylinder >= BX_FD_THIS s.media[drive].tracks) ||
    (sector > BX_FD_THIS s.media[drive].sectors_per_track)) {
```

If the check fails, the function returns after entering the result phase. If it passes, the values are stored and used in `do_floppy_xfer()`. The `do_floppy_xfer()` function at line 1646-1648 computes `logical_sector` from `cylinder`, `head`, and `sector`, then checks it against `media[drive].sectors` at line 1651. This secondary check prevents out-of-bounds image file access.

The `floppy_buffer[512]` and `scan_buffer[512]` are always used with exactly 512-byte transfers (hardcoded `sector_size == 0x02` check at line 1411), so buffer overflows of these arrays are not possible.

**Severity:** LOW - Validation is adequate. The double-check at `do_floppy_xfer()` prevents image file OOB access even if the initial check were bypassed.

### VULN-9: `increment_sector` can advance cylinder past image bounds (LOW)

**File:** `floppy.cc`, lines 2250-2278

**Description:** `increment_sector()` advances `cylinder[drive]` and clamps it to `media[drive].tracks` (line 2274). However, the next `do_floppy_xfer()` call will compute `logical_sector` using this cylinder value, and the check at line 1651 (`logical_sector >= media[drive].sectors`) prevents an actual out-of-bounds read/write. The floppy_xfer function performs an `lseek` to the computed offset, but this is bounded by the logical_sector check.

**Severity:** LOW - The bounds check in `do_floppy_xfer()` provides adequate protection.

### VULN-10: Format track - format_sector_bp array (LOW)

**File:** `floppy.cc`, lines 1313-1314

**Description:** `format_sector_bp[36]` is zeroed with a hardcoded limit of 36 at line 1313. During format DMA reads, sector IDs from the guest are used to index this array. Let me verify:

```c
// Line 1313: fixed at 36 entries
for (i=0; i<36; i++)
    BX_FD_THIS s.format_sector_bp[i] = 0;
```

The maximum `sectors_per_track` in the floppy type table is 36 (for 2.88MB floppies), and `sector_count` is clamped to `sectors_per_track` at line 1290-1293. The sector IDs from guest DMA are validated against the track geometry before being used.

**Severity:** LOW - Adequately bounded.

---

## 4. I/O APIC (`ioapic.cc`, `ioapic.h`) - LOW

### VULN-11: Redirect table index validation (LOW)

**File:** `ioapic.cc`, lines 183-191 (read_aligned), lines 221-234 (write_aligned)

**Description:** The `ioregsel` register is fully guest-controlled (set via MMIO write to offset 0x00, line 201). When reading/writing the data register (offset 0x10), the code computes:

```c
// Line 184 (read) / Line 221 (write)
int index = (ioregsel - 0x10) >> 1;
if (index >= 0 && index < BX_IOAPIC_NUM_PINS) {
    bx_io_redirect_entry_t *entry = ioredtbl + index;
    ...
}
```

`BX_IOAPIC_NUM_PINS` is 0x18 (24) and `ioredtbl` has exactly that many entries (line 111 of `ioapic.h`). The check `index >= 0 && index < BX_IOAPIC_NUM_PINS` correctly validates the index. If the index is out of range, the code falls through to `BX_PANIC`.

However, there is a subtle issue: `ioregsel` is `Bit32u`, so `(ioregsel - 0x10)` could underflow if `ioregsel < 0x10` (e.g., `ioregsel = 0x03`). Since `ioregsel` has type `Bit32u` and `index` is `int`, the subtraction `(ioregsel - 0x10)` produces a large unsigned value, which when assigned to `int index` and shifted right by 1, yields a large positive value on most platforms (implementation-defined for signed overflow, but practically positive). The `index < BX_IOAPIC_NUM_PINS` check catches this.

For `ioregsel` values like 0x03-0x0F, the code enters the `default` case of the switch. The expression `(0x03 - 0x10) >> 1` for unsigned arithmetic gives `0xFFFFFFF9 >> 1 = 0x7FFFFFFC`, which is larger than 24, so the check prevents access. Safe.

**Severity:** LOW - Index validation is correct and prevents OOB access to `ioredtbl[]`.

### VULN-12: MMIO write alignment check (INFORMATIONAL)

**File:** `ioapic.cc`, lines 76-99

**Description:** The `ioapic_write` function checks `a20addr & 0xf` at line 78, requiring 16-byte alignment for writes. Non-4-byte writes to offset 0 are accepted (lines 90-93), which allows 1-byte or 2-byte writes to the IOREGSEL register. This is a slight deviation from the spec (IOREGSEL should be 32-bit only), but does not cause memory safety issues since the value is just stored in a `Bit32u`.

**Severity:** INFORMATIONAL - No security impact.

---

## Summary Table

| ID | Component | Severity | Type | Line(s) | Exploitable? |
|----|-----------|----------|------|---------|-------------|
| VULN-1 | PCI IDE BM-DMA | **CRITICAL** | Heap buffer overflow | pci_ide.cc:271-299 | Yes - guest writes arbitrary data past 128KB buffer |
| VULN-2 | PCI IDE BM-DMA | MEDIUM | DoS via infinite PRD chain | pci_ide.cc:314-336 | Yes - CPU exhaustion |
| VULN-3 | PCI IDE BM-DMA | MEDIUM | Unvalidated PRD address | pci_ide.cc:271,329 | Possibly - depends on memory subsystem |
| VULN-4 | Serial UART | MEDIUM | TX FIFO off-by-one | serial.cc:1052 | Limited - intra-struct overwrite |
| VULN-5 | Serial Mouse | LOW | Logical buffer overflow | serial.cc:1793-1799 | No - modular indexing prevents OOB |
| VULN-6 | Serial Socket | LOW | No rate limiting | serial.cc:1576-1596 | No - FIFO correctly bounded |
| VULN-7 | Serial Config | INFO | No path validation | serial.cc:389-582 | No - host-controlled config |
| VULN-8 | Floppy | LOW | Sector validation | floppy.cc:1415-1429 | No - double-checked in do_floppy_xfer |
| VULN-9 | Floppy | LOW | Cylinder increment | floppy.cc:2250-2278 | No - bounded by logical_sector check |
| VULN-10 | Floppy | LOW | Format sector array | floppy.cc:1313 | No - bounded by geometry |
| VULN-11 | I/O APIC | LOW | Redirect table index | ioapic.cc:183-191 | No - properly validated |
| VULN-12 | I/O APIC | INFO | Write alignment | ioapic.cc:76-99 | No - cosmetic spec deviation |

---

## Recommendations

### Immediate (CRITICAL):
1. **VULN-1**: Add bounds checking in `bx_pci_ide_c::timer()` to ensure `buffer_top + size` does not exceed `buffer + 0x20000` before any DMA read/write into the buffer. Specifically:
   - Before line 298: `if ((buffer_top - buffer) + size > 0x20000) { /* error/truncate */ }`
   - Before line 283: verify that `buffer_top + sector_size` stays within bounds.

### Short-term (MEDIUM):
2. **VULN-2**: Add a maximum PRD count (e.g., 256) to prevent infinite chain walking.
3. **VULN-4**: Add `tx_fifo_end < 16` check at serial.cc line 1052 before writing to `tx_fifo[]`.

### Informational:
4. The floppy and I/O APIC code have adequate bounds checking for the attack surfaces examined.
5. The serial socket/pipe modes do not allow guest-controlled buffer overflows; the 16-byte FIFO is properly bounded.
