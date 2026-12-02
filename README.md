# Nikon D810 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (13225 functions)** for the **Nikon D810** (`D810_0114.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D810_0114.bin` (19.24 MB)
- **SHA-256**: `7340fa885cd1a3a5d527a866913726924f274f433f1910b849d8e7cf9b43356e`
- **Modules**: `a920_011300.bin`, `b920_114.bin`
- **Ghidra 12.2 Decompilation**: **13225 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D810_0114.bin
node open-camera-firmware.mjs unpack D810_0114.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D810_0114_mod.bin --brand nikon
```
