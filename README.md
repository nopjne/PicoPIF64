# PicoPIF64

**A modern replacement for the N64's PIF chip** — the component that handles IPL boot, BIOS, CIC communication, and controller polling.

> **Note:** This repository is a placeholder. Full source code will be released together with the PicoPIF hardware product.

---

## Overview

The PicoPIF replaces the stock Nintendo 64 PIF with a Raspberry Pi RP2040-based emulator. It preserves normal console behavior while adding features that were never possible on original hardware: booting without a cartridge, an in-game menu, save states, and reliable controller input even when the main CPU is hung.

**Pre-orders opening soon.** Two versions will be available:

- **PicoPIF-Clamp** — entirely solderless installation via a clip-on interposer
- **PicoPIF (hardmod)** — soldered replacement for a permanent install

---

## Features

### In-game menu

Open the on-screen menu at any time during gameplay (hold **Start** for two seconds, or press **Start + Z**). From the menu you can:

- **Return to game**
- **Save state**
- **Load state**
- **Reset game**
- **Reset to menu** (full system reset back to the no-cartridge boot screen)

![PicoPIF on-screen menu](docs/images/PicoPIF_OSM.jfif)

### Boot without cartridge

When no game cartridge is detected, IPL2 loads a built-in payload from PIF ROM instead of halting. The console boots to a usable state with no cart inserted — useful for diagnostics, development, and the built-in menu system.

![PicoPIF booting without a cartridge](docs/images/PicoPIF_no_cartridge.jfif)

### Controller reset

Reset the console from the controller without reaching for the power switch:

- Hold **A + B + R + Z** on controller port 1 for two seconds to trigger a reset

The physical reset button on the PicoPIF board is also supported (short press for soft reset, long press for hard reset).

### Reset from Visual Studio / VS Code

While developing or debugging PicoPIF firmware with **Cortex-Debug** (OpenOCD + GDB), restarting the debug session can trigger a cold reset of the N64 through the PicoPIF — handy when iterating on PIF behavior without power-cycling the console.

### Save and restore state

The in-game menu can snapshot and restore CPU, CP0, RSP, and related hardware state through a custom savestate protocol between the VR4300 and the PicoPIF. Game progress can be frozen and resumed from the menu.

### Always-on controller polling

Many HDMI mods expose an on-screen menu that relies on the N64 CPU to poll controllers. When a game hangs or crashes, that polling stops and the mod menu becomes unresponsive.

The PicoPIF polls controller port 1 on its own RP2040, independent of the VR4300. Controller shortcuts (menu, reset) and any features that depend on PicoPIF-side input keep working even when the main system is frozen.

---

## Installation

The goal is a **fully solderless** install using the **PicoPIF-Clamp**: a clip-on interposer that seats over the original PIF chip without modifying the motherboard.

For users who prefer a permanent mod, a **soldered hardmod** version is also available — the PicoPIF board replaces the stock PIF directly.

| PicoPIF-Clamp (connected) | PicoPIF-Clamp (disassembled) | Hardmod installed |
|---|---|---|
| ![PicoPIF-Clamp connected](docs/images/PicoPIF_Clamp_connected.jfif) | ![PicoPIF-Clamp disassembled](docs/images/PicoPIF_Clamp_disassembled.jfif) | ![PicoPIF hardmod installed](docs/images/PicReplacementInstalled.jfif) |

---

## Repository status

This project is **not public yet**. This repository exists as a placeholder ahead of the product launch. Firmware source, hardware design files, and build documentation will be published when the PicoPIF goes on sale.

For pre-order updates and availability, watch this repository or the product listing once it is announced.

---

## License

PicoPIF64 firmware is licensed under the [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html). See individual source files for copyright and licensing details.
