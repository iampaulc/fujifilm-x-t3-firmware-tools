# fujifilm-x-t3-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T3** (`FWUP0019.DAT`, v5.17).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T3** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0019.DAT` (v5.17, 50.14 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `9f2c75fd8a16a1d71b9218f6dbd3144b1f11820bcecd3a9608c8cda9f25f95a3` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0xf21000` | `0x11474f0` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x540274.bin` | `0x540274` | 32-bit | `0x1b4e000` | `0x1b5d588` | 1 | `decompiled/stream_01_0x540274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0019.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0019.DAT
node open-camera-firmware.mjs unpack FWUP0019.DAT unpacked/
```
