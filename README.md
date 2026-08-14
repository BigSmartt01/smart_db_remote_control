# Smart DB Remote Control

A personal WiFi-controlled 4-channel relay system for switching mains-connected appliances. The project is a self-contained hardware, firmware, and enclosure design built around an ESP32-S3, intended as a learning and workshop build — not employer or client work.

## Hardware summary

- **Controller:** ESP32-S3 (WiFi), firmware to be developed later with ESP-IDF / FreeRTOS.
- **Outputs:** 4-channel relay module for switching mains-connected loads.
- **Isolation:** mains-side switching is isolated from the low-voltage logic (optocouplers / isolated supply). Exact isolation ratings are tracked in `docs/safety.md` and are not finalized.

## Repository layout

| Path | Contents |
|------|----------|
| `docs/` | Design decisions, mistakes log, safety architecture, changelog, photos |
| `hardware/kicad/` | KiCad schematic and PCB project |
| `hardware/datasheets/` | Vendor PDFs referenced by the design |
| `firmware/` | ESP-IDF project (not started) |
| `enclosure/cad/` | CAD source for the enclosure |
| `enclosure/stl/` | Printable STL exports |
| `releases/` | Built `firmware.bin` files staged before a GitHub Release |

## Naming convention

Use **snake_case** for all folders, files, and (later) firmware variables and functions. Do not use camelCase, kebab-case, or spaces. Apply this from the first commit onward.

## Status

**Phase:** repository scaffolding only. No schematic, PCB, firmware, or enclosure design has been started.

## Safety notice

This project involves **mains voltage switching**. Anyone replicating the hardware should have the mains-side wiring inspected by a **qualified electrician** before energizing. Read `docs/safety.md` before working on or building this system.
