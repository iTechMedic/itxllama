# ITX-Llama Rev G — Changelog

Newest first. All changes are relative to Rev F.

**Status:** checked in KiCad (ERC, DRC and schematic/board parity). Not built or tested as a board yet. The files in `fabrication/` are still Rev F.

## 2026-12-31 — Move to GitHub

- **Changed (main board):** U3 (CS4237B) paste openings reduced by about 42% to cut down on solder bridges; the long pads stay for hand soldering. Added pin 1 dots at U3 and U6, and alignment marks FID1–FID4 beside them. DRC and parity results are the same as before.
- **Added (library):** footprint `FIDUCIAL_1mm_Mask2mm`; the U3 and U6 footprints updated to match the board.
- **Decided:** drop optical audio on Rev G in favor of full joystick B support. The OPL3 data-bus buffer is no longer needed. Not drawn yet.
- **Decided:** add a low-noise headphone amplifier to the line out to fix the low volume (notes §4). Not drawn yet.
- **Research:** which ISA signals the SOM brings out, and why a full 16-bit ISA slot isn't possible (notes §2).
- **Sourcing:** recorded the proposed OPL3 data-bus buffer, TI [SN74LVC245APWT](https://www.digikey.com/en/products/detail/texas-instruments/SN74LVC245APWT/1592206), in stock at Digi-Key. Notes only; not in the design yet.
- **Research:** plan for running both joysticks, the OPL3 module and optical audio together (notes §2).
- **Changed (main board):** U6 PCIe bridge from the obsolete PI7C9X118SL to **PI7C9X113SLFDE**. Pin-for-pin compatible; no copper or wiring changes. ERC, DRC and parity results are the same as before, and the netlist is identical.
- **Changed (library):** symbol `U_PI7C9X118SL` renamed to `U_PI7C9X113SL`, and its wrong default footprint (a 100-pin TQFP) corrected.
- **Sourcing:** Digi-Key carries U6 on tape and reel as [PI7C9X113SLFDEX](https://www.digikey.com/en/products/detail/diodes-incorporated/PI7C9X113SLFDEX/7353540). Also noted on the part in KiCad.
- **Sourcing:** the CPU module (P1) is now the ICOP **VEX-SOM**. Same 128-pin pinout, so no board change. Notes only.
- **Changed (main board):** inner copper from 0.5 oz to **1 oz** in the board stackup, as extra margin for the 5 V trace. No layout change; DRC results are the same. **1 oz inner copper must also be selected when ordering.** Adds $18 on a 5-board order, about $0.35 per board at volume.
- **Fixed (OPL3 module):** library links. Added library tables and the missing symbols and footprints, and named the 29 unnamed panel pieces. ERC warnings 444 → 0, DRC warnings 151 → 8, parity warnings 57 → 0. No wiring, copper or drill changes.
- **Fixed (main board):** PCIe net names `/PE0_CLK±`, `/PE0_CLK±_` and `/PE0_TX±` had + and − swapped. Names only; same connections and copper.
- Rev G changes applied to `kicad/`, on top of Rev F.
- Started this changelog.
- **Added (docs):** [REV-G-NOTES.md](REV-G-NOTES.md), with the findings, replacement parts and open items.

## 2026-12-17 — Mono audio fix

- **Fixed (main board):** J14 plug-detect pins 3/4, 7/8 and 11/12 disconnected in the schematic and on the board. RMIC, ROUT and RIN re-routed from pads 5, 9 and 13.
- **Added (docs):** map of the main 5 V path ([notes-images/5v-trunk.png](notes-images/5v-trunk.png)).

## 2026-12-16 — Research only

- Found the cause of the mono audio bug (J14 wiring).
- Checked power rail capacity. The weak spot is the 2.29 mm 5 V trace on In2.
- Priced 1 oz inner copper at JLC: +$18 on a 5-board order, about $0.35 per board at volume.

## 2026-12-14 — Replacement parts

- Identified PI7C9X113SLFDE as the drop-in replacement for the obsolete PCIe bridge U6. Changed in the design on 2026-12-31.

## Up to 2026-12-13 — First Rev G changes

**Main board**
- Changed the revision letter to G.
- **Added:** −12 V decoupling. C191 (0.1 µF) at U4; C192 (0.1 µF) and C193 (10 µF) at J23.
- **Fixed:** three zone-overlap DRC errors (zone priorities).
- **Fixed:** LOGO1 and LOGO2 library links.
- **Changed:** SW3 value `CH559_PRG` → `BOOTSEL` (label only).
- **Changed:** silkscreen trimmed off pads on J23, T1, J17, J4, J18, J14, J5, J38 and J13.

**Project library**
- **Added:** `sym-lib-table`, `fp-lib-table` and the missing footprints and symbols.
- **Changed:** 14 footprints refreshed from the board; U_RP2040 symbol synced; symbol library upgraded to KiCad 10 format.

**OPL3 module**
- **Changed:** op-amps U3, U6, U9, U12, U15 and U18 from TL074 to MCP6024.
- **Changed:** R2/3, R7/8, R12/13, R17/18, R22/23 and R27/28 from 6.8 kΩ to 100 Ω.

**Shelved:** joystick B, the S/PDIF jumper and ESD protection.
