# Display / OSD command protocol (downlink) — Nebular 154R-N

This complements the RX/heartbeat notes in this folder with the **downlink** side: the
image/display command the tag consumes, its CRC, and the finding that the downlink is
**AES-128 encrypted**. Derived from a clean dump of the stock **Hanshow Nebular 154R-N (C3HB)**
firmware (Telink TLSR825x, `CHIPID 0x5562`), disassembled in Ghidra with the TC32 module.

Full write-up + methodology (SWS dump with majority-vote error correction, Ghidra/TC32 setup,
RF landmarks): https://github.com/DerImWaldWohnt/hanshow-nebular-154r-re

> No firmware binary is distributed — this is original analysis only.

## Image upload command ("osd 15", handler `FUN_00017D08`)

Images go into one of **8 slots** (an 8 × 11-byte table in RAM).

**19-byte header**

| Offset | Field |
|---|---|
| 5 | slot index (0–7) |
| 7 | flags (low nibble = mode) |
| 11–12 | image/object id (uint16, must match the slot's stored id) |
| 17 | block count |
| 18 | block size, in units of 512 bytes |

**Then `block_count` blocks**, each prefixed by a **10-byte descriptor**:

| Offset | Field |
|---|---|
| 0–3 | uncompressed length |
| 4–5 | **CRC-16** of the (decompressed) block |
| 6–9 | on-wire length + flag: **bit 31 = compressed**, low 31 bits = on-wire length |

Per block the tag fills a 6144-byte (`0x1800`) buffer with `0xFF`, loads the data
(decompressing when bit 31 is set — raw also works, compression is optional), **verifies the
CRC**, and writes it to the panel at offset `block_index × block_size × 0x200`.

## Block CRC = CRC-16/XMODEM

Polynomial `0x1021`, init `0x0000`, MSB-first, no reflection, no final XOR. Verified against the
standard check value `CRC("123456789") = 0x31C3` and against the two on-chip CRC-16/CCITT tables
(application table and RF table).

```python
def _tab():
    t = []
    for i in range(256):
        c = i << 8
        for _ in range(8):
            c = ((c << 1) ^ 0x1021) if (c & 0x8000) else (c << 1)
            c &= 0xFFFF
        t.append(c)
    return t
TAB = _tab()

def crc16_xmodem(data, crc=0):
    for b in data:
        crc = ((crc << 8) & 0xFFFF) ^ TAB[((crc >> 8) ^ b) & 0xFF]
    return crc
```

## Downlink is AES-128 encrypted

`FUN_000250d8(key_ptr, data_ptr, out_ptr)` drives the Telink hardware AES engine (control
`0x800540`, data I/O `0x800548`, 16-byte key at `0x800550`), reached via a wrapper in the RF code.
So the proprietary downlink is **AES-128 encrypted** — consistent with the "encrypted protocol"
notes elsewhere.

The key is **not resident** in the AES registers at idle (verified live over SWS — see below);
it is loaded only during an actual decryption, which only occurs when a Hanshow access point
(driven by the back-end "ESL-Working" server) sends the tag a real packet. The key is
provisioned per tag/deployment. **Net effect: pushing an image to a *stock* tag over the air is
blocked without the full licensed back-end and that tag's key.** The practical route to using
these tags is to flash OpenEPaperLink once over the wire.

## Live memory read over SWS (useful for anyone with a base station)

Using the SWS programmer's `MSPIR <addr> [n]` / `MSPIW`, you can read/write **arbitrary live
memory** (SRAM/MMIO) of the running chip, not just flash. **The address argument is DECIMAL.**

- SRAM `0x840000` → `MSPIR 8650752 32` (matches the ram_code copied from flash `0xD000`).
- AES key register `0x800550` → `MSPIR 8389968 16` (all-zero at idle / unpaired).

With a Hanshow base station available, this is the way to capture the key: trigger a real
downlink and read the key register mid-operation.

## RF landmarks (cross-reference)

Channel 2 = 2401 MHz, Telink `PRIVATE_500K` GFSK, sync `1f 7c f0 c1 07`, preamble `AA AA AA AA`.
RF event dispatcher → a 6-entry handler table (RX/TX/idle register state switches). CRC-16/CCITT
is used by the RF layer too (second table copy adjacent to the sync word). These corroborate the
PHY parameters already captured on the RX side in this repo.

## Credits

Builds on the RX/heartbeat work in this repo (dustybee), slurdge.org's boot/OTA + RF capture,
the Ghidra TC32 module (trust1995 / rgov), the SWS programmer (kruzio1985), ATC_BLE_OEPL
(atc1441), and OpenEPaperLink / pvvx.
