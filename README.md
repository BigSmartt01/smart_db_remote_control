# Smart DB Remote Control

A personal Wi-Fi-controlled four-channel relay system for switching mains-connected appliances. The project includes a KiCad hardware design and is intended as a learning and workshop build, not employer or client work.

## Current design

- **Controller:** ESP32-WROOM development module shown in the main schematic. The README and design should be reconciled before changing to another ESP32 variant.
- **Outputs:** Four relay channels with optocoupler interfaces and override-sensing signals.
- **Sensing:** Current-sensing and voltage-sensing schematic sheets.
- **Power and returns:** The intended split is MCU and sensor returns on `GND1`, with relay driver/coil returns on AUX `GND2` through the optocoupler stage. The voltage-sensing sheet is on the MAIN domain. Its MCP6002 supply selector offers 3.3 V or 5 V; use 3.3 V for a direct ESP32-WROOM input unless the signal is otherwise limited. Verify domain separation and safety in the netlist and PCB layout before energizing.
- **Design state:** KiCad schematics and custom libraries are present. The PCB file is currently empty; no routed or fabricated board is included.

## Repository layout

| Path | Contents |
|------|----------|
| `AGENTS.md` | Repository instructions for AI agents and contributors |
| `prompt.txt` | Reusable prompt template for hardware changes |
| `docs/` | Design decisions, safety architecture, changelog, lessons learned, and reference material |
| `hardware/kicad/` | KiCad schematic sheets, PCB project, symbols, footprints, and 3D models |
| `hardware/datasheets/` | Vendor datasheets referenced by the design |
| `firmware/` | Firmware placeholder; implementation has not started |
| `enclosure/` | CAD and STL placeholders; enclosure design has not started |
| `releases/` | Reserved for release artifacts |

## Project status

The repository has progressed beyond initial scaffolding: the electrical schematics and component libraries are in place. The intended MAIN/AUX ground split is documented, but netlist/ERC review and PCB layout verification are still pending. The PCB is empty, firmware is not started, and enclosure CAD is not started. See `docs/safety.md` for unresolved safety and installation decisions.

## Naming convention

Use **snake_case** for project folders, files, and firmware variables and functions where tool conventions allow it. Keep vendor-mandated names and KiCad-generated names when renaming would break references.

## Safety

This project involves mains voltage. Treat mains-side conductors as live until proven isolated. Do not energize a build until a qualified electrician has inspected the mains-side wiring. Read `docs/safety.md` before working on or building the system. The schematic is not, by itself, evidence that a design is safe or compliant.
