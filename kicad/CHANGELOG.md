# ITX-Llama Rev G — Changelog

Newest first. All changes are relative to Rev F.

**Status:** checked in KiCad (ERC, DRC and schematic/board parity). Not built or tested as a board yet. The files in `fabrication/` are still Rev F.

## 2026-12-31 — Move to GitHub

- **Status:** the game port and MIDI layout is approved for prototyping. Physical validation is still outstanding.
- **Fixed (parts data):** C172, C174 and C175 (10 µF on the +12 V rail) now use LCSC C344022 (25 V). The KiCad files listed C140782, a 47 µF 6.3 V part. The Rev F order list already had C344022. No layout or value changes.
- **Fixed (parts data):** C179, C81, C82 and C83 (0.1 µF, 0402) now use LCSC C1525. The KiCad files listed a 30 pF part for C179 (C107004) and a 0603-size part for C81–C83 (C14663). The Rev F order list already had C1525. No layout or value changes.
- **Added (parts data):** LCSC part numbers for the 310 parts that had none: 288 copied from the Rev F order list, 6 substituted and 16 chosen for parts new in Rev G. The substitutions and reasons are in the notes, "Parts added in Rev G". No layout or value changes.
- **Added (main board):** stereo headphone amplifier on the line out: U20 (TI TPA6138A2), its own 3.3 V regulator U21, C200–C210, R139–R148 and D5. Gain is 2x. C33–C36 moved, values unchanged. Calculated, not bench tested (notes §4).
- **Changed (main board):** game port J22 moved 4 mm away from the serial port, so the gap is about 4.2 mm (was 0.2 mm). Its tracks were re-routed at the connector. Rev F rear I/O plates no longer fit the game port.
- **Added (library):** symbol `U_TPA6138A2`.
- **Checked:** ERC, DRC and parity after these two changes: 0 errors, 0 unconnected, 0 schematic mismatches, and the same 16 DRC warnings and 1 ERC warning as before.
- **Changed (parts data):** U18 and U19 now use LCSC C151394 (Diodes Inc. 74LVC1G17W5-7), because C7836 (TI SN74LVC1G17DBVR) was almost out of stock. C7836 stays as the approved alternative. Same pinout and package, no layout or value changes.
- **Changed (docs):** the prototype test limit for the shared `MIDI_OUT` line is now low under 0.8 V, preferably under 0.5 V, and high over 3.4 V. U19 runs from 3.3 V and sets the low limit.
- **Removed (main board):** the full-size Raspberry Pi header J29, with the tracks and vias that only led to it. The Pi Zero header J24 stays and is unchanged. A full-size Pi now needs an adapter.
- **Added (parts data):** LCSC numbers for R137 (C11702), R138 (C60490) and C199 (C1525) in the schematic and on the board. Value, package, tolerance and rating checked against each LCSC listing.
- **Changed (docs):** the R130 0 Ω test now requires the sound chip's serial port (SPE) to stay off from power-on, proven first with R130 at 1k. The F7 overload test now uses a current-limited setup instead of a short.
- **Checked:** ERC, DRC and parity after these changes: 0 errors, 0 unconnected, 0 schematic mismatches, and the same 16 DRC warnings and 1 ERC warning as before.
- **Changed (main board):** the Raspberry Pi MIDI input now has its own buffer, U19 (SN74LVC1G17, C7836), with C199 (0.1 µF), R137 (1k) and R138 (10k), powered from the Pi's 3.3 V. It replaces the R99/R100 divider, whose low level failed the Pi 4's limit by calculation. J24 and J29 are unchanged. Calculated, not bench tested.
- **Fixed (main board):** F1–F7 all carry LCSC C18203128 (1 A hold, 2 A trip) in the schematic and on the board. F3 and F4 pointed to C207017, a 1.8 A trip part, so the "2 A" label was wrong for those two.
- **Checked:** ERC, DRC and parity after these changes: 0 errors, 0 unconnected, 0 schematic mismatches, and the same 16 DRC warnings and 1 ERC warning as before.
- **Changed (docs):** the R130 joystick test moves to the Rev G prototype. Rev F is only measured with a probe at the game port; no parts are changed on it.
- **Changed (main board, layout review):** joystick B button 2 re-routed so it stays over ground all the way. New parts moved back to about 2 mm or more from the sound chip's pads, new vias kept at least 0.6 mm away, and C14 and C22 moved out by 0.7 mm and 0.5 mm. DRC: 0 errors, 0 unconnected, 0 schematic mismatches, and the same 16 warnings as before.
- **Fixed (main board):** the MIDI out buffer U18 is now SN74LVC1G17 (was SN74LVC1G126), and its pull-up R135 is 2.2k (was 4.7k). The old pair did not guarantee a valid high in every case.
- **Fixed (main board):** the F1–F7 fuse label now says 2 A trip (was 1.8 A), matching the part in the BOM.
- **Changed (main board, layout):** board updated to match the schematic for the changes below. 4 parts removed, 19 added, 4 moved (R92, R93, C127, C128), and C14 shifted slightly (see above). The game port, OPL3 header and all OPL3 signal tracks are unchanged. DRC: 0 errors, 0 unconnected, 0 schematic mismatches, and the same 16 warnings as before. Since approved for prototyping (see Status above).
- **Changed (main board):** optical audio removed (J38, U16, C124, C163) and joystick B wired to the game port (R124–R129, C194–C197).
- **Changed (main board):** game port protection. R128/R129 are now 4.7k. Added R130 (1k) so an older BIOS or driver that turns S/PDIF on should not overload U3, R131/R132 (4.7k) on joystick A's buttons, a MIDI out buffer (U18, C198, R134, R135) that tolerates pin 12 shorted to ground, and R133 (1k) on MIDI in. Calculated, not bench tested.
- **Changed (main board):** sound chip 5 V has its own net, `+5V_AUDIO`, through R136 (0 Ω). It used to pass through the optical jack's pin.
- **Changed (main board):** the 5.6 nF joystick capacitors (C127, C128, C195, C196) are now C0G 5% in 0603, and the 2.2k axis resistors are 1%.
- **Planned:** combined list of finished and agreed Rev G work added to the notes (§4). New items: automatic line-in selection, removing the full-size Pi header, moving the game and serial ports apart, and one shared BIOS for Rev F and Rev G with revision detection. None drawn yet.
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
