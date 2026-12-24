# Desk Buddy

<p align="center">
  <img src="images/board.png" alt="Desk Buddy board, top view" height="420">
  <img src="images/board_angled.jpg" alt="Desk Buddy board, angled view" height="420">
</p>

A custom ESP32-C3 board for a small battery-powered desk companion with an OLED screen. The goal is a device that shows the time, live weather and animated faces, and reacts to touch.

**Status: the PCB design is done, but the board has not been built or tested.** The firmware and case are not made yet.

## What is on the board

| Part | Choice |
|---|---|
| Controller | ESP32-C3-MINI-1 with Wi-Fi and Bluetooth LE |
| Power input | USB-C, with ESD protection |
| Battery | Single LiPo cell (500 mAh planned), charged by a BQ24074 that also runs the board while charging |
| 3.3 V supply | AP2112K regulator |
| Display | 4-pin I²C connector for a 128 × 64 OLED |
| Input | Touch pad built into the PCB (TTP223), plus RESET and BOOT buttons |
| Expansion | Test pads for a buzzer and an RGB LED |
| Board | 44 × 35 mm, 2 layers, 1.6 mm, four M2 mounting holes |

## Checks

| Check | Result |
|---|---|
| Schematic rules (ERC) | 0 errors, 0 warnings |
| Board rules (DRC) | 0 errors, 0 warnings, 0 unrouted connections |
| Schematic and board match | Yes |
| Battery life | About 44 hours, calculated from an assumed usage pattern, not measured |

## Before you build one

This board is not ready to order. Still open:

- Confirm part numbers, stock and footprints against the supplier drawings.
- Review the USB data line routing.
- Confirm that the factory can fill and cap the vias placed inside pads.
- Confirm the battery connector polarity by measurement. LiPo wiring varies, and reversed polarity is dangerous.
- The charger does not monitor battery temperature, so charging needs a thermal review first.

The full list is in [PROJECT_SPEC.md](PROJECT_SPEC.md), and the first power-up steps are in [BRINGUP.md](BRINGUP.md).

## Files

| File or folder | Contents |
|---|---|
| `DeskBuddy.kicad_pro`, `.kicad_sch`, `.kicad_pcb` | KiCad 10 project |
| `Buddy.kicad_sym`, `Buddy.pretty/` | Custom symbols and footprints |
| `DeskBuddy-schematic.pdf` | Schematic |
| `DeskBuddy.step` | 3D model of the board |
| `REVIEW_ONLY/` | Gerbers, drill file, parts list and placement file, for review only |
| `ERC.json`, `DRC.json` | Check reports |

The ESP32 module's 3D model is not included. To see it in the KiCad 3D viewer, download the [Espressif model](https://www.espressif.com/sites/default/files/3dmodel/ESP32-C3-MINI-1_20210903_0.STEP) and save it as `MINI.step` next to the project.
