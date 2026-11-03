# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated the voltage-sensing amplifier return to `GND1` and documented the intended MCU/sensor `GND1` and relay `GND2` split, MCP6002 supply selector limits, updated 3 A / 250 V fuse and Keystone 4628 holder details, varistor verification needs, and remaining review hold points in `docs/safety.md`.
- Updated `README.md` to reflect the present KiCad schematic and libraries, intended MAIN/AUX ground split, empty PCB, and firmware/enclosure status.

### Added

- Initial repository structure and documentation scaffolding (`docs/`, `hardware/`, `firmware/`, `enclosure/`, `releases/`).
- Added repository-wide contributor/agent guidance in `AGENTS.md` and a reusable hardware change prompt in `prompt.txt`.
