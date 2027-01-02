# ITX-Llama Rev G — Changelog

Newest first. All changes are relative to Rev F.

**Status:** checked in KiCad (ERC, DRC and schematic/board parity). Not built or tested as a board yet. The files in `fabrication/` are still Rev F.

## 2027-01-01 — Layout, power protection and test points

Adds 53 parts to Rev G (469 to 522, counting 13 test points) and removes none. Checked in KiCad only: nothing here has been built or bench tested.

**More room around the sound section**

- **Changed (layout):** the Crystal chip U3 moved 10 mm down, with its small parts and the game port, MIDI and sound tracks around it. This opens up the crowded area by the headphone amp.
- **Changed (layout):** the headphone amp U20 moved another 8 mm down and was turned around. Its 3.3 V regulator U21, the crystal X1, the op-amp U5 and the serial port driver U4 moved to suit. 97 existing parts moved in total. No existing part changed value.
- **Changed (layout):** vias near U3's pins were moved away again to keep hand soldering easy.

**Power and protection**

- **Added:** surge diodes at the ATX input: D6 on +5 V (SMBJ5.0A) and D7 on +12 V (SMBJ13A), each with 8 ground vias close by.
- **Added:** resettable fuses on the 5 V and 12 V pins that had none:

  | Fuse | Protects | Rating |
  |---|---|---|
  | F8 | External synth header J41, 5 V | 2 A |
  | F9 | I2C/OLED header J43, 5 V | 1 A |
  | F10 | Wavetable header J23, 5 V | 2 A |
  | F11 | Wavetable header J23, +12 V | 1 A |
  | F12 | Raspberry Pi header J24, 5 V | 3 A |
  | F13–F15 | Fans 1–3 | 1 A each |
  | F16 | Wavetable header J23, −12 V | 0.2 A |

  F16 is a BSMD1206-020-30V (LCSC C883118: 0.2 A hold, 0.46 A trip, 30 V), in line with F10 and F11. The −12 V capacitors C192 and C193 are now on the header side of it, and a short piece of the reset track to J23 was moved to make room.

- **Added:** reverse-current blocking for the Pi header (U22 LM74700, Q12 AO4406A, C211–C213), so a Pi powered from its own USB can't feed 5 V back into the board. Sized for Pi Zero-class boards: marginal for a Pi 4, not enough for a Pi 5.
- **Added:** static protection on the USB ports (U23–U26), PS/2 (U27, U28), serial port (D11–D14), and the mic, line out and line in jacks (D15, D16, D17).
- **3D view:** fixed the broken 3D model links on 17 models, including the game port, fan headers, SOM sockets, J41, J3, speakers and a few chips, and turned on the hidden one for J43. The fan header and L1–L4 models are close stand-ins. Display only: no copper or parts changed.
- **Kept as is:** the Pi power rating. Rev F couldn't run a Pi 5 either.
- **Not added:** static protection on the game port.

**Testing aids**

- **Added:** three power LEDs near the ATX connector: D8 (+12 V), D9 (+5 V) and D10 (+3.3 V), with R149–R151.
- **Added:** 13 test points: TP1 +12V, TP2 +5V, TP3 +3.3V, TP4 −12V, TP5 +5VSB, TP6 PWR_OK, TP9 +5VA, TP10 +3.3V_HP, TP11 +1.15V, TP12 +1.8V, and TP7, TP8 and TP13 for ground.

**AGP slot**

- **Added:** five 5.1k pull-ups to 3.3 V on slot pins that were left open on Rev F: ST0 (R152), ST2 (R153), ST1 (R154), PERR# (R155) and SERR# (R156). About 7 mm of the 3.3 V strip on the back was removed to make room. The front and inner 3.3 V strips are unchanged.

**Noise and layout cleanup**

- **Changed:** the sound section's 5 V track was re-routed away from the middle of the crystal and further from the OPL3 sound lines.
- **Fixed:** tight gaps caused by the moves were opened up again:

  | Spot | Before this update | Now |
  |---|---|---|
  | CD left to the amp's switching parts | 0.94 mm | 0.82 mm |
  | CD right to the amp's switching parts | 1.49 mm | 1.21 mm |
  | Crystal track to FB2's 5 V pad | 0.50 mm | 0.66 mm |
  | Line in left to line out right | 0.19 mm | 0.71 mm |
  | Line in left to line out left | 0.15 mm | 0.25 mm |

- **Changed:** ground vias added under U20, crooked tracks straightened, and small parts lined up (C208/C209, FB2, D7, D17, F14/F15, test points). Q12 moved away from the Pi header.

**Manufacturing and labels**

- **Fixed:** copper around the signal holes of the front LED D1 (drill now 0.8 mm, was 0.9 mm) and SATA connector J10 is now 0.155 mm, above JLCPCB's 0.15 mm minimum but below the 0.20 mm they recommend.
- **Changed:** 106 small board labels enlarged to 0.76 mm. Some labels are still 0.61–0.70 mm where there was no room.
- **Changed:** crowded labels separated: F12/Q12, C129/C130/C61/C131/C162, U22/C33/C207, and SDA/SCL/C212.
- **Changed (schematic):** new parts grouped under headings, overlapping labels separated, title block date updated.
- **Added (parts data):** LCSC C27438 for the WiFi sockets (J35), and a parts list with LCSC stock on 2027-01-01 and second sources ([ITX-Llama-v1revG-BOM.xlsx](ITX-Llama-v1revG-BOM.xlsx)).

**Docs**

- **Removed:** the picture of the 5 V path (`notes-images/`). The path is described in the notes.

**Checks:** DRC 0 errors, nothing unconnected, board matches the schematic, 18 known harmless warnings. ERC: 1 known harmless warning (U4's VSS pin is meant to sit on −12 V).

## 2027-01-01 — Amplifier moved

- **Changed (main board):** headphone amplifier U20 and 15 of its small parts moved from beside the mounting hole to just below jumpers J39/J40. The chip is now about 17 mm from the hole's ring (was 0.8 mm). The CD audio and internal MIDI tracks were re-routed around it. No part, value or connection changes. Not built or tested.
- **Changed (printing):** most of the amp's small parts now have printed labels. The J39 and J40 names moved to the right of the jumpers.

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
- **Added (docs):** map of the main 5 V path (removed again on 2027-01-01).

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
