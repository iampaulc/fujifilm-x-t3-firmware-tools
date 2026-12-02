# Fujifilm X-T3 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-T3** (Unknown, Type 6) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (XP5 Signed Setup Envelope)**
- **Firmware Tested**: `FWUP0019.DAT` (v5.17, 50.14 MB)
- **SHA-256**: `9f2c75fd8a16a1d71b9218f6dbd3144b1f11820bcecd3a9608c8cda9f25f95a3`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0xf21000` | `0x11474f0` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x540274.bin` | `0x540274` | 32-bit | `0x1b4e000` | `0x1b5d588` | 1 | `decompiled/stream_01_0x540274.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0019.DAT
node open-camera-firmware.mjs unpack FWUP0019.DAT unpacked/
```
