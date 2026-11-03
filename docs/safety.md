# Safety architecture

This project switches **mains voltage**. Treat every mains-side conductor as live until proven isolated. Replication requires inspection of mains-side wiring by a **qualified electrician** before first energization.

## Scope

Safety here covers isolation, ratings, enclosure, and independent mechanical overrides. Firmware cannot be the only off path.

## Relay rating and isolation

**TODO:** Record relay contact voltage/current rating for the intended load type, coil voltage, dielectric strength / isolation voltage between coil and contacts, and creepage/clearance on the board.

- Contact rating: TODO
- Coil / drive: TODO
- Isolation (coil–contact): TODO
- Board creepage / clearance (mains vs SELV): TODO

## Wire gauge per circuit segment

**TODO:** Finalize conductor sizes after load and fuse design.

| Segment | Expected voltage / role | Wire gauge | Notes |
|---------|-------------------------|------------|--------|
| Mains inlet to isolator | Mains | TODO | |
| Isolator to override / relay commons | Mains | TODO | |
| Relay outputs to loads | Mains | TODO | Per-circuit, match load and protection |
| Low-voltage logic, GPIO, WiFi module | SELV | TODO | Separate routing from mains |
| Isolated AC-DC secondary | SELV | TODO | |

## Enclosure IP rating and compartment separation

**TODO:** Choose IP rating for the install environment and document how mains and low-voltage compartments are physically separated.

- Target IP rating: TODO
- Mains compartment: TODO
- Low-voltage / ESP32 compartment: TODO
- Barriers, slots, and cable glands: TODO

## Override switch (mains-side bypass)

The override is a **mains-side** path that can force a circuit on or off **independent of the relay coil and independent of firmware**.

**TODO:** Document per-channel vs master override, switch type (maintained), and how it is wired so a stuck relay or crashed MCU cannot prevent isolation or intended local control.

- Wiring: TODO
- Independence from firmware: required (not optional)
- Labelling: TODO

## Whole-box isolator switch

A single isolator disconnects **all** mains into the box.

**TODO:** Specify switch rating, pole count (all live conductors as required by local code), location, and lockable-off if needed.

- Isolator type / rating: TODO
- Location on enclosure: TODO

## Power supply isolation

The schematic shows two HLK-5M05 AC-DC modules and an ESP32-WROOM development module. In this KiCad 10 project, power-symbol values `GND1` and `GND2` create separate global nets. The MCU and both sensing sheets now use `GND1`; the relay driver/coil sheet uses `GND2`. The voltage-sensing output `zmpt_sig` is referenced to `GND1`, matching the MCU ADC reference. This is the intended low-voltage domain split. Confirm it with a generated netlist and ERC, and audit the optocoupler input/output paths so no direct electrical connection bridges the domains. The separation between each HLK module's primary and secondary also depends on the selected module, layout, and installation.

**TODO:** Record module part number, input range, output, isolation voltage, and certified safety standard (e.g. IEC 62368-1).

- Module: TODO
- Isolation spec: TODO
- Earth / protective bonding of metalwork: TODO

## Schematic safety review notes

These are design-review findings, not evidence that the circuit is safe or compliant.

- **Fuse:** The project owner reports the mains fuse has been changed to a 3 A, 250 V cartridge fuse in a Keystone 4628 holder. The schematic now shows the Keystone 4628 holder (designator F2); the holder's published rating is 5 A at 250 V AC ([Keystone catalog](https://keystone-europe.com/wp-content/uploads/2019/11/fuse-clips-contacts-holders.pdf)). Record the exact fuse part number, its breaking capacity and time/current characteristic, and verify the holder is the exact selected model. Confirm the fuse and wiring protect every downstream conductor and suit the actual load types. The holder is rated above the reported fuse current, but the fuse's exact part and system-level protection still need review.
- **Varistor:** The project owner reports RV1 is rated 260-275 V, selected for the expected Nigerian supply range. Record the exact part number and identify whether this figure is the varistor voltage or the maximum continuous AC voltage. Verify continuous operating voltage, clamping voltage, surge energy, fuse coordination, and failure mode from that exact part's datasheet before use.
- **MCP6002 / voltage sense:** `hardware/datasheets/MCP6002.pdf` is included. Microchip's [MCP6002 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP6001-1R-1U-2-4-1-MHz-Low-Power-Op-Amp-DS20001733L.pdf) specifies a 1.8-6.0 V supply range, so 3.3 V operation is supported. U10 and `zmpt_sig` are now in the `GND1` domain. The voltage-sensing sheet includes an `OP-AMP_VCC` selector with `+3V3 MAIN` and `+5V MAIN` choices. For a direct ESP32-WROOM input, select `+3V3 MAIN` and verify the waveform stays within the MCU's input range; with a 5 V setting, add a suitable divider or clamp. Verify bias, peak amplitude, startup behavior, and input protection. Espressif specifies an ESP32-WROOM-32 recommended supply of 3.0-3.6 V and GPIO high-level input up to VDD+0.3 V; do not use the absolute limit as the intended signal level ([ESP32-WROOM-32 datasheet](https://documentation.espressif.com/esp32-wroom-32_datasheet_en.html)).
- **Relay and terminal ratings:** The schematic selects SMIH-05VDC-SL-A relays ([local datasheet](../hardware/datasheets/SMIH_Relay.pdf)) and TBP01R1-508 terminal blocks ([Same Sky datasheet](https://www.sameskydevices.com/product/resource/tbp01r1-508.pdf)). Check the exact relay datasheet rating against resistive, inductive, motor, lamp, or capacitive inrush loads; do not infer that the 3 A inlet fuse makes every 3 A load safe. Check wire size, terminal selection, PCB copper, and connector temperature rise as a complete path.
- **Main switch and protective earth:** U7 is a three-pin connector labelled `MAIN SWITCH`, not a specification for a rated isolator. Document the actual external switch part, pole count, voltage/current rating, and how it disconnects all required live conductors. The schematic's J11 mains inlet is two-pin; define the protective-earth path and enclosure class (or document why PE is not applicable) before enclosure or layout work.
- **Mains sensing transformers:** ZMPT101B primary circuitry is mains-connected and must stay in the mains zone. Obtain and record the exact transformer's insulation, working-voltage, and safety approvals. Do the same for each current transformer and its wiring; galvanic sensing alone does not establish a compliant isolation barrier.
- **Schematic connections:** The voltage-sensing sheet already uses hierarchical `AC_LIVE` and `AC_NEUTRAL` labels, and its parent sheet has corresponding pins. This path is present in the current source files; still verify connectivity in the generated netlist/ERC. `override*_sense` is a child-to-parent status signal: use `output` on the child hierarchical labels and on the parent sheet pins. A local label on the parent net has no direction setting. Direction fields document signal flow and inform ERC; they do not change electrical connectivity. The current child labels and parent sheet pins are both set to `input`, so their directions are semantically reversed even if the pair matches. Also audit `rl*_sig` and `override*_sense` end-to-end to ensure their wires do not directly connect `GND1` and `GND2`; optocouplers only preserve separation when their input and output circuits stay on their respective domains.
- **PCB and enclosure:** The PCB file is empty and no enclosure design is present. Creepage, clearance, slots, separation barriers, wire routing, strain relief, fuse access, and touch protection cannot be assessed from this schematic-only project state.

## Inspection and first power-up

- Do not power mains until a qualified electrician has inspected the mains-side wiring and the isolation, protection, enclosure, and earthing decisions above are resolved.
- First power-up: isolator off, visual check, then controlled energization with no loads if possible.
- Keep `docs/mistakes.md` updated if a safety assumption is wrong.
