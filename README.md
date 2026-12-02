# Valeton GP-200 — Safe Firmware Updater (Windows 11)

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6.svg?logo=windows)](https://www.microsoft.com/windows)
[![Download](https://img.shields.io/badge/Download-v0.1.0--beta.1%20(.exe)-2ea44f.svg)](https://github.com/jonaspimenteldev/valeton-gp200-firmware-update-win11/releases/download/v0.1.0-beta.1/valeton-gp200-firmware-update-win11.exe)
[![Status](https://img.shields.io/badge/Status-BETA-amber.svg)](#)

A lightweight, standalone portable desktop firmware updater for the **Valeton GP-200 (Standard / R / X)** and **Valeton GP-200LT**, built to solve the **Windows 11 (`KB5077181`) USB MIDI firmware update freeze/timeout bug** safely and effortlessly.

![Valeton GP-200 Safe Firmware Updater Preview](assets/preview.png)

---

## Download

- **Direct download (Windows 10/11 portable `.exe`):** [Download `valeton-gp200-firmware-update-win11.exe` (`v0.1.0-beta.1`)](https://github.com/jonaspimenteldev/valeton-gp200-firmware-update-win11/releases/download/v0.1.0-beta.1/valeton-gp200-firmware-update-win11.exe)
- **All releases:** [GitHub Releases](https://github.com/jonaspimenteldev/valeton-gp200-firmware-update-win11/releases)
- No installation required — just double-click `valeton-gp200-firmware-update-win11.exe` to run.
- Windows SmartScreen may show a warning on first launch because the binary is community-published; click **More info → Run anyway** if prompted.

---

## Why This Tool Exists

On Windows 11 (24H2+ / `KB5077181`, tracked in [`microsoft/MIDI#944`](https://github.com/microsoft/MIDI/issues/944) and acknowledged in [Valeton's Windows 11 Technical Notice](https://www.valeton.net/win11-technical-notice/)), the official Valeton GP-200 software frequently hangs at 0% or drops out with *Request Timeout* during firmware updates due to conflicts between `usbmidi2.inf` (`USBMidi2-ACX`) / `Valeton GP200 SubDevice` and legacy WinMM MIDI transfers.

This standalone updater fixes that automatically:
- Uses the modern **Windows WinRT MIDI** stack (`Windows.Devices.Midi`).
- Automatically detects driver conflicts on `VID_84EF` (both in Normal Mode and on the separate Bootloader USB PID) and applies Microsoft's inbox **`wdma_usb.inf`** (`usbaudio.sys`) strictly to the MIDI/Bootloader node — never touching `USBCCGP` or Audio ASIO — then restarts `MidiSrv`.
- Saves a backup of your original Valeton `oemXX.inf` so you can restore the **Valeton ASIO audio driver** in 1 click after updating.
- Automatically reboots the pedal from Normal Mode into **Firmware Update / Bootloader Mode** (`FIRMWARE_JUMP` + `ADDR_SYS_SOFTWARE_JUMP`) and waits for USB re-enumeration before flashing.
- Implements the exact byte-for-byte USB MIDI SysEx firmware protocol (`F0 7E 48 ... F7`) verified against the official `GP-200.exe` updater.

---

## Supported Hardware

| Model | Status | Notes |
| :--- | :---: | :--- |
| **Valeton GP-200 / GP-200R / GP-200X** | Supported | Full validation, auto Win11 driver fix & SysEx flashing |
| **Valeton GP-200LT** | Supported | Full validation, auto Win11 driver fix & SysEx flashing |
| **Valeton GP-200JR** | **Blocked** | Explicitly rejected to prevent cross-model flashing |

---

## How to Use (3 Simple Steps)

1. **Connect your GP-200** directly to a PC USB port (avoid unpowered USB hubs) and close the official Valeton editor or any DAW.
2. **Choose your `.bin` firmware file** — the app automatically verifies the `FRMW` header, hardware model, 8-bit checksum (`0x0E`), SHA-256 signature, 4-section table, and `Boot V0.0.5+` version label integrity.
3. **Click `Atualizar GP-200 Agora`** — confirm the safety prompt (and click **Yes** if Windows UAC asks to adjust the MIDI driver). Wait until the progress bar finishes and the GP-200 reboots on its own.
4. *(Optional)* Click **`Restaurar driver de áudio (ASIO) da Valeton`** to switch back to the Valeton ASIO driver for recording.

> **Need technical tools?** Click **`Avançado`** in the top bar to reveal Dry-Run simulation, manual MIDI IN/OUT selection, live SysEx Monitor, manual Bootloader entry, Device Manager shortcut, and full technical logs.

---

## Built-in Safety Guarantees

- **Pre-flash static validation:** refuses corrupted files, bad checksums (`0x0E`), truncated binaries, or incompatible models (`GP-200JR`).
- **Boot `V0.0.5+` awareness:** warns if the version tag at `0x58` deviates from the official `Vxxx` format.
- **Strict driver scoping:** only touches `VID_84EF` MIDI/Bootloader nodes using trusted Microsoft inbox `.inf` files under `C:\Windows\INF\`.
- **Safe Recovery Mode:** the GP-200's resident bootloader is never overwritten by a `.bin` firmware file. If an update is ever interrupted:
  1. Unplug the power adapter while keeping the **USB-C cable connected**.
  2. Hold footswitches **`+`** and **`CTRL`** + the **`PARA`** knob.
  3. Reconnect power while holding until **`Firmware Update/Restore`** appears on screen, then re-flash the official firmware.

---

## Disclaimer

This is an independent, community-developed tool and is **not affiliated with or endorsed by Valeton or Hotone Audio**. Always keep a backup of your presets before updating firmware. Use at your own risk.

Developed by [@jonaspimenteldev](https://github.com/jonaspimenteldev).
