# Safety architecture

This project switches **mains voltage**. Treat every mains-side conductor as live until proven isolated. Replication requires inspection of mains-side wiring by a **qualified electrician** before first energization.

## Scope

Safety here covers isolation, ratings, enclosure, and independent mechanical overrides. Firmware cannot be the only off path.

## Relay rating and isolation

**TODO:** Record relay contact voltage/current rating, coil voltage, dielectric strength / isolation voltage between coil and contacts, and creepage/clearance on the board.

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

Logic power comes from an **isolated** AC-DC module so the ESP32-S3 side is galvanically isolated from mains.

**TODO:** Record module part number, input range, output, isolation voltage, and certified safety standard (e.g. IEC 62368-1).

- Module: TODO
- Isolation spec: TODO
- Earth / protective bonding of metalwork: TODO

## Inspection and first power-up

- Do not power mains until a qualified electrician has inspected the mains-side wiring.
- First power-up: isolator off, visual check, then controlled energization with no loads if possible.
- Keep `docs/mistakes.md` updated if a safety assumption is wrong.
