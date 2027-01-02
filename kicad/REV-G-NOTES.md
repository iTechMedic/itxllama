# ITX-Llama Rev G — Working Notes

Running log of everything found, changed and still to do for the Rev G board.

- **Rev G files:** this folder (`kicad/`)
- **Original Rev F:** branch `upstream-main`, for comparison
- **KiCad version:** 10.0.x. The board file is already in KiCad 10 format. The schematic is still in KiCad 8 format: open it in KiCad 10 and save once.
- **Before editing files outside KiCad:** close KiCad first (no `.lck` files present).

_Last updated: 2026-12-31_. Dated list of changes: [CHANGELOG.md](CHANGELOG.md).

---

## 1. Changes made in Rev G

### Main board (`ITX-Llama.kicad_sch` / `.kicad_pcb`)

| # | Change | Details |
|---|---|---|
| 1 | Revision letter F → G | Title block in schematic and board, plus the silkscreen "Revision G" text. The copyright line is unchanged. |
| 2 | SW3 value `CH559_PRG` → `BOOTSEL` | Leftover name from the earlier CH559 design. The switch is wired to the RP2040 BOOTSEL net. Label only; same part. |
| 3 | Project library tables added | New `sym-lib-table` and `fp-lib-table` pointing at `llama_shared`. ERC went from 1,109 warnings to 8. |
| 4 | −12 V decoupling added | **C191** 0.1 µF 0402 (LCSC C1525) at U4 (GD75232) pin 10.<br>**C192** 0.1 µF 0402 (C1525) and **C193** 10 µF 0603 25 V (C344022) at J23 pin 22.<br>All three are in the schematic, placed and routed, each with its own GND via. C50 pad 1 got an explicit GND trace because C191 blocked its pour path. |
| 5 | Zone overlap errors fixed | Priority 1 set on F.Cu AGNDZONE, F.Cu GNDZONE and In1 AGNDZONE. The filled copper is unchanged and DRC errors went from 3 to 0. |
| 6 | Logo links fixed | LOGO1 → `llama_shared:LLAMA_LOGO`. LOGO2 → `llama_shared:LOGO_retrodreams`; it used to point at the TinyLlama library. This cleared the long-standing schematic/board mismatch. |
| 7 | Silkscreen trimmed off pads | Outline lines crossing pads were cut back (0.1 mm margin) on J23, T1, J17, J4, J18, J14, J5 and J38. J13 lost its duplicate bottom edge; it now shares J42's line. |
| 8 | **Mono audio bug fixed (J14)** | The plug-detect switch pins **3/4 (mic), 7/8 (line out) and 11/12 (line in)** are now unconnected (no-connect flags in the schematic, no net on the board). Each audio net now reaches only its real contact pin: LMIC→2, RMIC→5, LOUT→6, ROUT→9, LIN→10, RIN→13.<br>**Board copper:** removed the pad-to-pad links. Re-routed RMIC from pad 5 (F.Cu), ROUT from pad 9 (F.Cu) and RIN from pad 13 (B.Cu), because their traces used to leave from the switch pad. Zones refilled.<br>**Mic:** tip (pin 2) carries the signal through C73; ring (pin 5) gets bias through R64 2 kΩ (Sound Blaster/Crystal convention). Before the fix, a mono (TS) mic plug grounded the ring, and the closed switch then grounded the tip as well. See §2. |
| 9 | **U6 PCIe bridge: PI7C9X118SL → PI7C9X113SLFDE** | Pin-for-pin replacement for the obsolete part. Value, symbol name, datasheet link and a Digi-Key note changed. Footprint, copper and netlist are unchanged. See §3. |
| 10 | **Inner copper 0.5 oz → 1 oz** | Extra margin for the main 5 V trace. In1 and In2 set to 1 oz in the board stackup, with the core reduced so the total stays 1.6 mm. No traces moved. **It must also be selected in the JLC order,** see §4. |
| 11 | PCIe net labels corrected | + and − swapped in the names of `/PE0_CLK±`, `/PE0_CLK±_` and `/PE0_TX±`, so they now match the SOM's pin names. Names only: same connections, same copper. |
| 12 | **Easier assembly of U3 (sound chip) and U6 (bridge)** | **U3 paste openings cut from 0.30 × 2.475 mm to 0.27 × 1.6 mm** (about 42% less paste, to reduce solder bridges). The long copper pads are kept on purpose, for hand repair. Bold pin 1 dots added at U3 and U6. Four 1 mm alignment marks (FID1–FID4) added, two beside each chip. No traces or part positions changed. |
| 13 | **Buffer for the Raspberry Pi MIDI input** | U19 (74LVC1G17) with C199, R137 and R138 replaces the R99/R100 divider. It runs from the Pi's own 3.3 V. J24 is unchanged. See §2. |
| 14 | **F1–F7 fuses standardized** | All seven carry LCSC C18203128 (BHFUSE BSMD0603-100-6V, 1 A hold / 2 A trip). F3 and F4 pointed to C207017, which trips at 1.8 A. |

### Project library (`llama_shared.kicad_sym` / `llama_shared.pretty`)

- **Symbol library:** upgraded to KiCad 10 format.
- **Added:** footprints `P_CONN_01X05`, `P_CONN_01X09` and `LOGO_retrodreams`, plus symbols `P_MT32PI` and `P_MT32PI_GND` (for J13/J42).
- **Footprints refreshed from the board:** J_CONN_WAVETABLE, J_CONN_RPI_SMD, J_CONN_RPI_SMD_PI3, J_WEMOS_D1_MINI, U_EMC2303, U_QFN40P700X700X90-57N, T_PULSE_H1102NL, J_USB_A_ETH_C3000093, J_PS2_KMDGX, J_USB_A_C456021, J_AUDIO_ABA-JAK-027-K24, J_TE_5145263-3, J_TOSLINK_ZGY133T10 and P_CONN_01X05. The board copies were treated as the correct, tested versions.
- **Added for the OPL3 module:** power symbols `FM5_*` and `FM6_*`; footprints `XO_SMD7050`, `U_SOIC-14_3.9x8.7mm_P1.27mm` and the `PANEL_*` breakaway tabs, corners and fiducials. All copied from the module's own files.
- **U_RP2040 symbol:** replaced with the schematic's copy (pin 45 is power output).

### OPL3 module (`opl3module/`)

The values below were confirmed on real hardware.

- **Op-amps:** U3, U6, U9, U12, U15 and U18 changed from TL074 to **MCP6024**. The TL074 can't run on the module's single +5 V rail. The symbol graphic is still U_TL074, which is pin-compatible.
- **Resistors:** R2/3, R7/8, R12/13, R17/18, R22/23 and R27/28 changed from 6.8 kΩ to **100 Ω**. The 8.2 kΩ resistors (R4/5, R9/10, …) are unchanged.
- **Scope of the two changes above:** value fields only, in both schematic and board.
- **Library cleanup (2026-12-31):** the module now has its own library tables, pointing at the shared `llama_shared` library one folder up. The 29 unnamed panel pieces (tabs, corners, fiducials) now have names and are marked board-only. The netlist, drill files and copper are unchanged.

### Check results after these changes

**Main board**

- **ERC: 1 warning.** U4's VSS pin sits on −12 V, which is expected.
- **DRC: 0 errors, 0 unconnected, schematic/board parity OK.** 18 warnings remain:
  - 10 library-version notes: some footprints differ from the library copies.
  - 8 isolated copper islands on the breakaway panel frame. These are intentional.

**OPL3 module**

- **ERC: 0 warnings** (was 444).
- **DRC: 0 errors, 0 unconnected, schematic/board parity OK** (was 57 parity warnings). 8 warnings remain (was 151), all isolated copper on the panel frame.

---

## 2. Findings from the review and datasheet checks

### PCIe link (SOM ↔ U6 bridge)

Checked against DMP's SOM-128-EX schematic and the bridge datasheet.

- **SOM TX → bridge RX:** + and − are swapped (P1.A41 TX− → U6 RP, A43 TX+ → RN). **This is fine:** the bridge inverts RX polarity automatically, and that's on by default.
- **Bridge TX → SOM RX:** correct, through C86/C87.
- **REFCLK:** swapped (A45 CLK− → C85 → REFCLKP). It's an AC-coupled clock, so this only shifts it 180°, and Rev F boards work. Fix it only if PCIe gets re-routed anyway.
- **C84/C85 (0.1 µF in series on REFCLK):** required by the bridge datasheet. Correct.
- **SOM TX coupling caps:** already on the SOM, so the carrier board doesn't need its own.
- **Net labels:** they were backwards (e.g. `/PE0_CLK+` sat on the SOM's CLK− pin). Corrected on 2026-12-31. The names now follow the SOM pins, so `/PE0_TX±` and `/PE0_CLK±_` meet the opposite-polarity pins at U6. That is the swap described above, not a new error.
- **Trace impedance:** DMP specifies 100 Ω differential. The board's PCIe pairs are 0.127 mm traces with a 0.178 mm gap, about 110–135 Ω. The PE0_RX pair also has about 5 mm of length mismatch, PCIe TX and CLK about 2 mm, and SATA about 2.7 mm. It works, but with little margin.

### CS4237B sound chip: S/PDIF vs joystick B

Source: datasheet DS213PP4.

- **Decision (2026-12-31): drop optical on Rev G.** It goes away in favor of full joystick B support, so the SPS change and buffer chip below are no longer needed. Done in the schematic and on the board.
- **S/PDIF enable:** needs both CSPE (C4) and SPE (I16). Output is on SDOUT, pin 67. **SPE is the bit that takes joystick B's pins;** CSPE only sets the S/PDIF format and does nothing alone.
- **Joystick speed:** JR1/JR0 at I/O 538h bits 1–0, 00 slowest (default) to 11 fastest. Keep the other bits 0. The datasheet gives no times. It can be tried on Rev F from DOS with `DEBUG` (`o 538 01`).
- **Joystick-B button pins:** with SPE=1, FSYNC (69) and SCLK (62) are always outputs. A joystick-B button press would then short a driven pin.
- **SDIN (64):** mixed into the DACs.
- **SPS bit:** moves the serial port (optical) from the joystick-B pins to XD4–XD1, so optical and joystick B can work together. Those pins are the OPL3 module's data bus (J41) on Rev F, so it needs a buffer chip.
- **Win98 driver:** `CWDAUDIO.INF` `EnableDSPSerialPort=4` turns optical out on; `0` turns it off.
- **Earlier plan, only needed if optical comes back:** turn SPS on, disconnect XD0–XD7 from J41, and connect the OPL3 data bus to the ISA data bus through a buffer (§3). Buffer: A side = D0–D7, B side = J41 FM_D0–7, OE = `/~{FM_CS}`, DIR = `/~{FM_RD}`, 3.3 V supply with 0.1 µF. Feed the optical buffer U16 pin 2 from U3 pin 5 instead of 67, and wire joystick B to J22 pins 10/11/13/14.
- **Fallback:** one 3-pin jumper on pin 67 choosing joystick B or optical, with series resistors on the button lines.
- **BIOS:** SPS is bit 0x04 of the fourth hardware config byte that the BIOS loads into the CS4237B at every boot. No EEPROM or separate app is needed. Rev F and Rev G would need different BIOS files: with SPS on, Rev F loses optical and the OPL3 module.

### Raspberry Pi MIDI input: a buffer instead of a divider (2026-12-31)

Rev F cuts the 5 V MIDI signal to 3.3 V with two resistors, R99 (20k) and R100 (10k). The low level then depends on the pull-up inside the Pi, and Raspberry Pi's documents disagree about it for the Pi 4:

| Source | Pull-up at 3.3 V |
|---|---|
| [Pi 4 datasheet](https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-datasheet.pdf) | 18k to 73k |
| [GPIO documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html) (BCM2711) | 33k to 73k |
| [Compute Module 4 datasheet](https://datasheets.raspberrypi.com/cm4/cm4-datasheet.pdf) | 33k to 73k; its 18k figure is for 1.8 V |

mt32-pi turns this pull-up on. The Pi 4 needs a low under 0.8 V.

- **Calculated worst case, old divider:** 0.865 V with a 33k pull-up, 1.19 V with 18k. Both fail on paper. Rev F works in practice, so this is a margin problem, not a known fault.
- **Calculated, other dividers:** 6.8k/10k passes at 33k but not at 18k. 4.7k/6.8k passes both, but loads U3 more. No divider stops current flowing into an unpowered Pi.
- **With U19 (calculated):** the Pi sees about 0.29 V low and 2.87 V high, even with 18k pulls.
- **Guaranteed by the [74LVC1G17 datasheet](https://www.diodes.com/assets/Datasheets/74LVC1G17.pdf):** the input accepts 5.5 V at any supply voltage, and leakage is at most ±10 µA with the supply at 0 V. It is specified from 1.65 V up. Below that the output is undefined, but it can't rise above the Pi's 3.3 V (calculated).
- **R137 (1k)** limits the current if the Pi's pin is ever set as an output. **R138 (10k)** holds the Pi's 3.3 V net at 0 V when no Pi is fitted.
- The buffer feeds J24, the only Pi header on Rev G.
- **Clearance (calculated):** U19 is at most 1.45 mm tall and sits under the corner of a Pi Zero. J24's socket is 8.5 mm tall, so at least 7 mm is left. A standoff at that corner will not fit.
- **Still to test:** see the prototype tests in §4.

### Other review findings

- **Sound card resources:** only IRQ7 and DRQ1/DACK1 reach the CS4237B, so Sound Blaster, MPU-401 and full-duplex WSS share them. About 20 SOM GPIOs are unused (GP51–55 sit next to the IRQ7 one). More IRQ/DMA lines depend on the Vortex86EX pin-mux.
- **ISA signals on the SOM** (Vortex86EX datasheet Rev 1.3, §11.3.29, matched against the board wiring; not tested): the unused pins next to the Crystal's carry IRQ10/11/12/15 and TC (GP51–55), SA16–19 (GP40–43), SBHE and BALE (GP46–47), and MEMR, MEMW, IOCS16, MEMCS16 (GP32–35). IRQ3–6, SYSCLK, OSC and REFRESH are one more group, and SD8–15 another. Neither is assigned, and no 8-pin port is free.
- **16-bit ISA:** the chip supports 16-bit transfers, but adding SD8–15 means giving up COM1 or the SD card. The only DMA channel brought out is DRQ1/DACK1, which the Crystal uses. There is no 16-bit DMA, so a slot would be partial at best. A buffer adds drive strength and 5 V levels, not missing signals.
- **−12 V dependence:** the board needs −12 V from the ATX supply for U4 (serial) and J23 (wavetable). Many picoPSU-style supplies provide little or none.
- **Hard-to-buy parts:**
  - CS4237B: discontinued; only surplus and broker stock remains.
  - SOM: single source (DMP/ICOP), now sold as the ICOP VEX-SOM.
  - ATtiny84: a DIP part that has to be hand-programmed.
- **Stackup:** 4-layer JLC 1.6 mm. Outer layers are 1 oz (35 µm). Inner layers were 0.5 oz (15.2 µm) up to Rev F and are **1 oz (30.4 µm nominal) in Rev G**.
  - In1 is solid GND.
  - In2 is mostly a GND pour but also carries the main +3.3 V, 5 V (VCC) and +12 V distribution traces.
  - All 425 parts are on the top side.
  - Regulators are linear only, with no switching supplies.

### Power rail capacity (checked 2026-12-16)

**Decided 2026-12-31: Rev G uses 1 oz inner copper.** The figures below are for the old 0.5 oz inner layers (Rev F). With 1 oz, the inner traces have about half the resistance, so their voltage drop is about half and their heating roughly a third to a half. These are estimates, not measurements. Vias and outer traces are unchanged.

**Method:** a DC current-flow solve over the actual copper (tracks and vias) from the ATX connector J1 to each load. Heating uses IPC-2221/2152-style estimates; voltage drop is copper resistance. These are estimates, not measurements.

**Where the power comes from:**
- **Main rails:** 3.3 V, 5 V, 12 V, −12 V and 5VSB come straight from the ATX connector; none are regulated on the board.
- **Local LDOs:** all well within rating.
  - U7 AP7165 (600 mA, 3.3 V → 1.15 V): feeds the PCIe bridge core, ~0.3 A.
  - MIC5219 (500 mA) ×4: 5VSB → 3.3VSB, the PCM5102 DAC supplies, and RP2040 3.3 V. Small loads.
- **Fuses and ferrites:** fine.
  - Fuses F1–F7 (BSMD0603-100, 1 A hold / 2 A trip) on the USB, PS/2 and game-port 5 V: OK for 500 mA USB ports.
  - FB2 (BLM15PX601, 900 mA) feeds the CS4237B: OK.
  - FB4–FB7 (4 A): OK.

**Voltage drop: fine on every rail.**

| Rail | Drop at a realistic load |
|---|---|
| 5 V | ~50–150 mV, worst at the USB ports (~4.85 V there) |
| 3.3 V to the AGP slot | ~30 mV at 3 A, ~55 mV at 6 A |
| 12 V | ~0.1 V |

**Heating: the 5 V trunk is the weak spot.**

- **5 V (VCC):** almost all 5 V current from J1 runs through one **2.29 mm trace on In2 (0.5 oz)**. It runs down x ≈ 66 mm from y ≈ 60 to 135 mm, beside the SOM.
  - Typical full system (SOM, Pi 4, wavetable, AGP card 5 V, 2 USB devices, about 4.6 A total): the trunk carries **3–4 A**, an estimated **+17–35 °C** rise.
  - Heavy load (Pi 4 at 2 A, AGP 5 V at 2 A, about 6 A): about 5.5 A, **+60 °C or more**. Too hot.
- **3.3 V to the AGP slot:** the In2 5.08 mm / 3.81 mm traces carry all the slot's 3.3 V current. A typical 3 A card gives about +6–30 °C (depending on estimate method); a heavy 6 A card (AGP spec max) gives about +27 °C or more. OK for typical cards, marginal for power-hungry ones.
- **12 V:** fine (about 1 A max to the slot).
- **Pi header:** a single via carries most of the Pi's 5 V. Fine for a Pi Zero 2 (~0.5 A) or a typical Pi 4 (~1 A), marginal above 1.5 A.

To see the 5 V path in KiCad, highlight net VCC and show only In2.

**How to verify on a Rev F board (power copper is the same as Rev G):**

1. **Bench test (most accurate; board not powered).**
   - Setup: a bench supply in constant-current mode with the voltage limit at 0.5 V and no ATX PSU attached. Connect + to J1's 5 V pins (4, 6, 19, 20, 21) and − to J5 pins B2/B3 (AGP 5 V, on the underside of the slot).
   - Measure with the meter probes right on the pins, not on the supply clips.
   - Expected at room temperature: **about 53 mV per amp** (2 A → 107 mV). About half that means the inner copper is thicker than modelled; more means thinner.
   - Step 1 A → 2 A → 3 A, waiting 10 min at each step. Log the mV reading and the board-surface temperature over the trunk.
   - The trunk's average temperature rise is the mV increase during the soak in percent ÷ 0.39 (°C).
   - Stop if the surface rises more than 40 °C.
2. **Real-use current.** Use a DC clamp meter on all the red (5 V) ATX wires, under real use: SOM at its normal clock (no overclock), the Pi running MT32-Pi and playing MIDI, a game or 3D benchmark running on the AGP card, and USB devices plugged in. The bench test (step 1) covers the "what if" higher currents, so nothing needs to be stress-tested. This checks the 4.6 A / 6 A load assumptions. Also measure the orange wires (3.3 V) and yellow wires (12 V).
3. **Real-use drop and heat.** Under the same load, measure mV between J1 pin 4 and the Pi header's 5 V (Rev F: J29 pin 2, predicted 16.7 mΩ × current; J29 is removed on Rev G, so use J24 pin 2 there, not recalculated) and between J1 pin 4 and J5 B2 (53 mΩ). Measure the surface temperature over the trunk after 30 min. To see the trunk's path in KiCad, highlight net VCC and show only In2.

The heating estimates disagree widely (IPC-2221 inner-layer rules give about +33 °C at 2 A; methods that account for the GND planes spreading heat give much less), so measurement is the deciding test.

**Fix options:**

1. **Chosen for Rev G: order the PCB with 1 oz inner copper** (a JLC option). This doubles the inner-trace capacity with no layout change.
   - JLC online quote, 2026-12-16: 4 layers, 188.1 × 188.1 mm (board plus breakaway frame), 1.6 mm, HASL, other settings at defaults.
   - **Added cost:** +$18 on a 5-board order, and about $0.35 per board at volume.
   - Bare PCB only, excluding shipping and assembly.
   - JLC's limit is 0.09 mm trace and gap for 1 oz on 4 layers ([copper weight guide](https://jlcpcb.com/help/article/jlcpcb-copper-weight)). Our smallest inner trace and clearance are 0.127 mm.
2. **Widen the In2 5 V trunk** to about 5 mm, and/or add a parallel 5 V trace or pour on the bottom layer (B.Cu, 1 oz). Add more vias (3–6) where the rails change layers.
3. **A 6-layer board with real power planes** would remove the problem completely, but it costs more per board and needs a full re-route.
4. **Confirm on a Rev F board first:** run a heavy load (Pi 4, an AGP card, USB devices) and check the board surface over the trunk and around J1 with an IR thermometer. Also measure 5 V at the SOM and the USB ports.
- **OPL3 module project:** had 444 ERC and 151 DRC warnings, mostly broken library links. Cleaned up on 2026-12-31.

### Mono audio bug: J14 audio jack wiring (found 2026-12-16)

**Likely cause: the stacked audio jack's plug-detect switch shorts left to right.**

- **Source:** the J14 datasheet, LOTES ABA-JAK-027-K24 ("Smart Jack 3 port", LCSC C962118), page 2 schema. Each port has:
  - **x2 and x5:** the two plug contacts, tip and ring.
  - **x3 and x4:** an *isolated* plug-detect switch, which pin x5's spring pushes through an insulator.
  - **pin 1:** sleeve/ground; pins 21 and 31 join it internally.
- **Footprint ↔ datasheet:** pad 2–5 = 2–5, pads 6/7/8/9 = 22/23/24/25, pads 10/11/12/13 = 32/33/34/35.
- **How the board wires it:**

| Port | Left net on | Right net on | Result |
|---|---|---|---|
| Line out (green, port 2) | `/LOUT` → 22 + **23** | `/ROUT` → **24** + 25 | Switch 23–24 ties L to R |
| Line in (blue, port 3) | `/LIN` → 32 + **33** | `/RIN` → **34** + 35 | Switch 33–34 ties L to R |
| Mic (red/pink, port 1) | `/LMIC` → 2 + **3** | `/RMIC` → **4** + 5 | Same pattern (mic is mono anyway) |

  - The schema shows the detect switch open with no plug, so it **closes when a plug is inserted**. That shorts the CS4237B's LOUT and ROUT together through the switch, giving mono output. Line-in is also summed to mono.
  - The rest of the audio path checks out as true stereo: CS4237B LOUT/ROUT, OPL3 module (YAC512 CH1/CH2 → MCP6024 → J41), line-in (J39/J40), CD-in (J34), Pi DAC (PCM5102A OUTL/OUTR), and wavetable (J23 pins 24/20).
- **Confirm on a real Rev F board:** power off, plug a 3.5 mm plug into the green jack, and measure between J14 pads 7 and 8 (or between C34's and C33's jack-side pads). About 0 Ω means confirmed; it should read open with no plug.
- **Rev G fix: done (2026-12-17).** Pins 3/4, 7/8 and 11/12 are unconnected; only pins 2/5, 6/9 and 10/13 carry audio. See §1 change 8. Cost: nothing, a wiring change only.
- **Field fix for existing Rev F boards:** cut or lift jack leg 23 *or* 24 (pad 7 or 8), and 33 *or* 34 (pad 11 or 12) for line-in.

### U3 sound chip assembly: solder bridges and orientation (checked 2026-12-31)

Checked to reduce solder bridges and wrong-way-round placement on U3.

- **Correct as designed:** 0.5 mm pitch, 0.30 mm pad width, pin order and centering all match the CS4237B datasheet. The 0.20 mm gap between pads is above JLC's 0.13 mm minimum for black solder mask.
- **Likely cause of bridges:** U3 uses KiCad's `HandSoldering` footprint. Its pads are 1 mm longer than standard (2.475 mm against 1.475 mm) and the paste openings matched them, so each pin got about 68% more paste than standard. Not proven; bent leads on old-stock chips can also cause bridges.
- **Orientation:** the only pin 1 mark was a 0.12 mm hairline. The chip is no help: pin 1 is an ink dot or a dimple, and the package also has round molding marks.
- **Fixed in Rev G:** see §1 change 12.
- **Keep the long U3 pads.** Boards are repaired by hand, and about 1.4 mm of pad shows past each pin for the iron. Don't swap in the standard footprint.
- **U6 bridge is harder to repair:** 0.4 mm pitch, shorter pads, and a pad underneath that needs hot air.
- **Risk to watch:** less paste on a long pad can spread thin and leave a weak joint.
- **More Rev F boards:** ask the assembler to reduce the U3 stencil openings the same way. This needs a new stencil but no board change.

**When ordering Rev G**

1. Generate new fabrication files. The Rev F ones still have the old paste openings.
2. Ask the assembler to confirm the U3 paste openings (0.27 × 1.6 mm).
3. Send a photo with pin 1 circled. In KiCad's top view it is the top pin on the left side, by the "U3" label.
4. Check old-stock chips for bent or oxidized leads, and bake them.
5. Inspect the first few boards for bridges and weak joints before running the rest.

---

## 3. Replacement components

### U6 PCIe-to-PCI bridge: PI7C9X118SL is obsolete

The **PI7C9X118SL** (datasheet DS40301 Rev 6-4, July 2025) is marked "PART OBSOLETE". It was discontinued on 2025-07-10, with a Digi-Key last-time-buy date of 2025-09-10. JLC C1546923 had 1 left.

**Replacement: PI7C9X113SLFDE. Now used in Rev G** (changed 2026-12-31). Pin-for-pin compatible, checked against datasheet DS40300 Rev 7-2 (Jan 2026).

- **Pinout:** all 128 pins and the exposed pad (129) compared one by one between the two datasheets, and against our symbol and board nets. 127 names are identical. Pins 3 and 5 are named SMBCLK/SMBDAT instead of SCL/SDA but do the same job here.
- **Package:** same 14 × 14 mm body, 16 × 16 mm lead span, 0.4 mm pitch and lead size, so the footprint is unchanged.
- **Exposed pad size not given:** the 113SL text and pin table list an exposed ground pad, but its drawing doesn't show or size it. The 118SL's is 5.10–5.99 mm, and our footprint uses 5.2 mm. Check it on a real chip.
- **Power:** same 1.1–1.2 V core and analog rails, so the existing +1.15 V rail works unchanged.
- **Straps:** pin 128 (TM0) is the only pin with a new function: high now selects SMBus, which was reserved on the 118SL. This board ties TM0 and TM1 to GND, which selects EEPROM mode, the same as today. No EEPROM is fitted on the bridge, only pull-ups R79/R80, so both chips boot with their built-in defaults.
- **IDs:** same vendor 12D8, device E113, revision 00 and class code, so the BIOS, DOS and Win98 see the same device. `ITXBIOS.ROM` contains no bridge-specific ID reference. **No BIOS change is needed.**
- **Differences, all harmless:**
  - Buffer: 10 KB instead of 8 KB (larger upstream read buffer).
  - Max payload: 512 bytes instead of 256; the link negotiates down.
  - SMBus mode available, but unused.
  - Power: about 350 mW typical, versus under 400 mW.
  - Temperature: industrial −40 to 85 °C, versus 0 to 75 °C.
- **Lifecycle:** marked "not recommended for new designs" in 03/2025, then **that label was removed in 01/2026**. Keep an eye on it.
- **Where to buy:** Digi-Key carries it on **tape and reel** as [PI7C9X113SLFDEX](https://www.digikey.com/en/products/detail/diodes-incorporated/PI7C9X113SLFDEX/7353540) ("X" = tape/reel; same chip). It's the only orderable part number in the current datasheet. Search results also show cut tape and Digi-Reel for small quantities, and 1,000-piece reel pricing. Stock figures varied between Digi-Key's regional pages (2026-12-31), so check the live page. A JLC/LCSC listing is not confirmed; if they don't carry it, send JLC the parts.
- **Risk:** possible undocumented silicon differences. Build and test one board with your usual PCI cards in DOS and Win98 before a batch.

**Alternatives considered (all need a redesign, so not recommended):**

| Part | Notes |
|---|---|
| PI7C9X111SL (Diodes' official replacement) | Same package but different pinout (REFCLK 7/9, PERST 36, REVRSB strap) and 1.0 V rails, so the area needs re-routing and the regulator changing. |
| TI XIO2001 (HTQFP-128) | Active part, but different pinout and 1.5 V core. |
| ASMedia ASM1083 (LQFP-128) | Different pinout, 1.2 V core, known spurious-IRQ quirk. |
| ITE IT8893E (LQFP-128) | Different pinout; lifecycle unknown. |

### P1 SOM (Vortex86EX, `P_SOM-128-EX`): now the ICOP VEX-SOM

**Use the ICOP VEX-SOM** (part number `VEX-SOM`). It is the current version of this module and fits the board with no changes. Pinout checked 2026-12-14; shop listings re-checked 2026-12-31.

- **DMP shop:** the link in the main README (shop.dmp.com.tw/INT/products/25) now returns 404.
- **ICOP VEX-SOM:** ICOP is DMP's sister company. This is a 400 MHz Vortex86EX with 128 MB DDR3 and 7.5 MB SPI flash, a 45×28 mm module with 2×64 pins at 1.27 mm pitch.
  - **Pinout matches the board's symbol on all 128 pins.** Checked against the VEX-SOM manual Rev 2.0; the only differences are names like VSS/GND and VCC_IN/VCC.
  - The README already says SOMs from DMP or ICOP work after flashing `ITXBIOS.ROM`.
  - An industrial-temperature version, VEX-SOM-X, also exists.
- **Availability:**
  - [ICOP eShop](https://icop-shop.com/product/vex-som/): listed, standard lead time 10–15 business days, price on request. The page still says "Out of stock" (2026-12-31).
  - [WDL Systems (US)](https://www.wdlsystems.com/ICOP-VEX-SOM-Vortex86EX-128pin-CPU-Module-128MB-DDR3): $92 each, $84 at 100 or more. The page still says "Out of Stock -- Contact Us for Lead Time" (2026-12-31).
  - The modules appear to be built to order, so get a quote and lead time in writing.
- **No other drop-in module found.** No 128-pin Vortex86EX2 SOM exists as far as I could find. ICOP's EX2 module, the VEX2-DIP168 (600 MHz dual-core), has a different connector and pinout.

**DDR3 risk (checked 2026-12-14):**

- The Vortex86EX (and EX2) memory controller only supports DDR3, so the module can't move to newer memory.
- **Who's still making it:**
  - Samsung stopped DDR3 in 2024 and SK hynix in 2023.
  - Micron is winding down its MT41K line.
  - Nanya, Winbond and ISSI still make DDR3/DDR3L for industrial use. ISSI has committed to long-term supply; Winbond's capacity is reportedly booked through 2027.
- **Effect:** prices are rising and allocation is tight. Expect SOM prices to rise and lead times to grow.
- **Who decides:** the DRAM is on the SOM, so DMP/ICOP choose and buy it. Their industrial customers face the same problem.
- **Action:** when asking ICOP for a quote, also ask about the VEX-SOM's long-term supply, which DRAM it uses, and whether they'll send a last-time-buy notice.

**Fallback options, from least to most work:**

1. **Order VEX-SOMs from ICOP or a distributor** (WDL Systems, Contradata, ipc2u). No board change.
2. **Stockpile modules** before each batch. The SOM plugs into a header, so modules can be moved between boards.
3. **Make our own SOM-128-compatible module:** a small daughterboard with the Vortex86EX chip, DDR3 and SPI flash, using the same 2×64 pinout so the ITX-Llama doesn't change.
   - Chip: TFBGA-288, 16×16 mm, 0.8 mm pitch, 16-bit DDR3. Likely needs 6 layers and DDR3 length matching.
   - Needs chip supply and reference design from DMP, plus a BIOS port.
4. **Redesign around a Vortex86EX2 module** (e.g. VEX2-DIP168). This means a new connector and pinout, a new BIOS, and re-testing DOS sound compatibility. Effectively a new board.

### U3 CS4237B-KQ sound chip: supply

Discontinued Cirrus/Crystal part (TQFP-100). Only broker and surplus stock remains, and JLC doesn't sell it, but JLC can assemble chips you send them.

- **Counterfeits:** the risk of fake or remarked chips is high for a 1990s part. Test a small sample on a real board (Sound Blaster, WSS, OPL and the mixer) before buying more.
- **Old stock:** bake the chips before reflow (moisture-sensitive TQFP). Check the leads for oxidation and that they solder properly.
- **Lead-free:** "-KQ" is probably the tin-lead finish ("Z" suffix = lead-free). This matters for RoHS (EU sales).

### J5 AGP 3.3 V slot (TE 5145263-3, LCSC/JLC C4924602)

Checked 2026-12-14.

- **JLC/LCSC:** **0 in stock**, pre-order only, about $20.26 each, full reel 48. It's an Extended part.
- **TE status:** listed as Active, which per TE's definitions includes "built to order". Expect a lead time rather than shelf stock. Newark quoted from about $12. Mouser and Digi-Key couldn't be checked; their sites block automated lookups, so check them by hand.
- **Brokers:** Components-Store claims ~14,000 at ~$2.70. Unverified.
- **Alternatives:** other 3.3 V-keyed AGP slots from Foxconn, Lotes or Winning (e.g. Winning W2S-124-A2A-3P2P, seen new on eBay). AGP slots follow the AGP spec's standard footprint, but **check the key position (3.3 V), pin-1 orientation and the board-lock/retention pegs** against `J_TE_5145263-3` before buying.
- **Plan:** place a JLC pre-order early, or buy from TE or a distributor and send the slots to JLC for assembly.

### Parts added in Rev G

| Ref | Part | LCSC |
|---|---|---|
| C191, C192 | 0.1 µF 0402 X7R 16 V | C1525 |
| C193 | 10 µF 0603 X5R 25 V | C344022 |
| U18 | Diodes Inc. 74LVC1G17W5-7, SOT-23-5, MIDI out buffer (Schmitt-trigger input) | C151394 (approved alternative: TI SN74LVC1G17DBVR, C7836) |
| U19 | Diodes Inc. 74LVC1G17W5-7, SOT-23-5, Raspberry Pi MIDI input buffer | C151394 (approved alternative: TI SN74LVC1G17DBVR, C7836) |
| C199 | 0.1 µF 0402 X7R 16 V | C1525 |
| R137 | 1k 0402 1% | C11702 |
| R138 | 10k 0402 1% | C60490 |
| F1–F7 | BHFUSE BSMD0603-100-6V, 1 A hold / 2 A trip | C18203128 |
| C127, C128, C195, C196 | 5.6 nF 0603 C0G 5% 50 V, Murata GRM1885C1H562JA01D | C440183 |
| R134 | 220 Ω 1206 1% 0.25 W, Yageo RC1206FR-07220RL | C137353 |
| R136 | 0 Ω 0603, 0603WAF0000T5E | C21189 |
| R124, R127, R128, R129, R131, R132 | 4.7k 0402 1% | C105871 |
| R125, R126, R135 | 2.2k 0402 1% | C114762 |
| R130, R133 | 1k 0402 1% | C11702 |
| C194, C197 | 1 nF 0402 C0G 50 V | C76947 |
| C198 | 0.1 µF 0402 X7R 16 V | C1525 |
| OPL3 U3/6/9/12/15/18 | MCP6024 (replaces TL074) | — |

### Part numbers changed from the Rev F order list (2026-12-31)

All other part numbers that were blank in KiCad were copied from the Rev F order list. Each one was checked against the JLCPCB listing for value and size. Stock is JLCPCB's on 2026-12-31.

| Ref | Rev F list | Rev G | Why |
|---|---|---|---|
| R39, R117 | C784580, 200 Ω 0.5% (10 in stock) | C25087, 200 Ω 1% (1.59 million) | Stock. These are in the speaker circuits, where 1% is fine. |
| C30, C68 | C326881, 2.7 nF C0G 16 V (154) | C77034, 2.7 nF C0G 5% 50 V, Murata GRM1885C1H272JA01D (18,624) | Stock. Same value, size and material, higher voltage rating. |
| J41 | C2685129, 2x10 socket (12) | C2897411, 2x10 socket, HCTL PM254-2-10-Z-8.5 (21,193) | Stock. Same 2.54 mm pitch and 8.5 mm height. Check the pin size against the 1.016 mm holes before ordering. |
| U6 | C1546923, PI7C9X118SL | C1546877, PI7C9X113SLFDE (18) | Obsolete part, already replaced in Rev G. Digi-Key remains the main source. |

**Out of stock or low at JLCPCB (not changed):** U3 CS4237B (0), U7 AP7165-SPG-13 (0), J4 PS/2 (0), J5 AGP (0), J17 USB/Ethernet (0), U6 (18), J14 audio jack (45), U11 EMC2303 (69), J42 (239).

**No part number on purpose:** J35 (D1 Mini module, not in the Rev F order list), mounting holes, logos and the board outline.

### Buffer for the OPL3 data bus (proposed, not in the design yet)

**Not needed now that optical is dropped (2026-12-31).** Kept for reference. Lets the OPL3 module, both joysticks and optical audio work at the same time. See §2, "CS4237B sound chip".

- **Part:** TI **SN74LVC245APWT**, TSSOP-20, 0.65 mm pitch. [Digi-Key](https://www.digikey.com/en/products/detail/texas-instruments/SN74LVC245APWT/1592206).
- **Stock and price (seen 2026-12-31):** 3,492 in stock. $1.50 for 1, $1.09 each at 10, about $0.83 each at 250.
- **Same chip, other packaging:** SN74LVC245APWR (large reel). Out of stock at Digi-Key on 2026-12-31.
- **Avoid:** SN74LVCH245A (the "H" version has bus-hold; acceptable for a prototype only), the DGVR package (0.4 mm pitch), and 74HC245/74HCT245.
- **Still to check:** the YMF262 input levels against the buffer's 3.3 V outputs.

### ESD part researched (not used, see §5)

- **USBLC6-2SC6:** JLC C7519, Extended part, about $0.16, about 5.9k in stock.

---

## 4. Still to do

### Combined status (2027-01-01)

**Done in the design files (not built yet)**

- PCIe bridge changed to PI7C9X113SLFDE
- Mono audio bug fixed (J14)
- 1 oz inner copper set for the 5 V rail (must also be selected in the order)
- −12 V filter capacitors added
- U3 paste reduced; pin 1 dots and alignment marks added at U3 and U6
- OPL3 module values corrected (MCP6024 op-amps, 100 Ω resistors) and its library cleaned up
- PCIe net names, zone overlaps, logo links and silkscreen fixed
- Optical audio removed (J38, U16, C124, C163), joystick B wired to U3, and the game port, MIDI and audio 5 V protection parts added (R130–R136, U18, C198). **The game port and MIDI layout is approved for prototyping (2026-12-31).** Physical validation is outstanding: the prototype tests below are still open.
- Raspberry Pi MIDI buffer added (U19, C199, R137, R138) and F1–F7 set to one part number
- Full-size Pi header (J29) removed. The Pi Zero header (J24) stays; a full-size Pi needs an adapter, whose fit is not checked yet
- Headphone amplifier added on the line out (U20, U21)
- Game port (J22) moved 4 mm away from the serial port (J8)
- Sound section spread out: U3 moved 10 mm down, amplifier U20 moved below J39/J40 and then another 8 mm down
- Surge diodes on the ATX +5 V and +12 V inputs (D6, D7)
- Resettable fuses on the header, Pi, wavetable and fan power pins (F8–F16)
- Reverse-current blocking on the Pi header's 5 V (U22, Q12)
- Static protection on USB, PS/2, serial and the audio jacks (not the game port)
- Three power LEDs and 13 test points
- Pull-ups on five open AGP slot pins (R152–R156)

**Agreed, not drawn yet**

- More 5 V trace improvements beyond the 1 oz copper (widen the In2 trunk where there is room)
- BIOS: one file for Rev F and Rev G, with board revision detection (see below)

**Notes on line-in and the BIOS**

- **Line-in by jack sense (dropped 2027-01-01):** jumpers J39/J40 stay, because some builds wire them to switches on the case. Kept for reference: J14's line-in switch (pads 11/12) is a single isolated contact that closes when a plug goes in (from the datasheet schema, not measured). It can't carry the audio itself; using it that way is what caused the mono bug. Use it only as a control signal, with a pull-up, driving a two-channel analog switch chip between the jack and `/INT_MIDI_L`/`/INT_MIDI_R`. The switch chip must suit signals that swing below ground, or sit on the biased side of the coupling capacitors. Side effect: a cable left plugged in mutes the internal Pi or wavetable input.
- **One BIOS for both boards (goal, 2026-12-31):** Rev F and Rev G should share a single BIOS file. Two separate checks:
  - **OPL3 module detection stays.** The BIOS already tests whether a module is fitted. With optical dropped, the module connects the same way on both boards and SPS stays off, so the same code works for both.
  - **Board revision detection (new):** only sets the defaults. Rev G: joystick B on, optical off. Rev F: optical still available. A resistor to ground on one unused SOM GPIO would identify Rev G; Rev F has nothing on that pin, so the BIOS must turn on a pull-up before reading it. Choose the pin with the BIOS maintainer before layout.
  - **Fallback:** without revision detection, one BIOS still works using the existing joystick menu option, set by hand.
  - **Windows 98 driver:** the INF turns digital output on for every board (`EnableDSPSerialPort` = 4), which would undo the BIOS setting on Rev G. Set it to 0 in the shared driver; Rev F users who want optical can turn it back on in the registry.

### Open after the 2027-01-01 layout update

- [ ] **Measure a real PI7C9X113SL's ground pad.** The datasheet doesn't give the pad size; ours is 5.2 × 5.2 mm.
- [ ] **Second sources** for J14 (audio jack) and J17 (USB/Ethernet jack). LCSC stock is low or none, and no second source has been found.
- [ ] **J41 pin size check** against the real OPL3 module header.
- [ ] **Wavetable −12 V fuse (F16):** check a real card on the prototype. F16 holds 0.2 A.
- **Pi power:** the Pi header suits Pi Zero-class boards. It is marginal for a Pi 4 and not enough for a Pi 5.
- **Pi sound lines:** they have no series resistors. Don't power the Pi from its own USB while the PC is off.

### Required before ordering Rev G

- [ ] **Select 1 oz inner copper in the JLC order.** The default is 0.5 oz, and the Gerber files don't set it. Order settings: 4 layers, 1.6 mm, outer copper 1 oz, **inner copper 1 oz**. Check it on the quote before paying.
- [x] **Fix the mono audio bug:** done in Rev G (§1 change 8). Still worth running the continuity test on a Rev F board to confirm the diagnosis, and checking stereo on the Rev G prototype.
- [x] **Change U6 to PI7C9X113SLFDE:** done 2026-12-31 (§1 change 9). Order as PI7C9X113SLFDEX (reel) from Digi-Key.
- [ ] **Open and save the schematic in KiCad 10** to finish the format upgrade.
- [ ] **Generate Rev G fabrication files** (Gerbers, BOM, pick-and-place) for both the main board and the OPL3 module. The files in `kicad/fabrication/` are Rev F. Refill zones (press B) before plotting.
- [ ] **Check stock on single-source parts:** SOM, CS4237B and PI7C9X113SL. Decide whether to send JLC the bridge.
- [ ] **CS4237B supply:** test a small sample before buying more, and bake the chips before assembly. See §3.
- [ ] **AGP slot (J5) supply:** JLC has 0 stock (pre-order ~$20). Check Mouser, Digi-Key and Newark for TE 5145263-3, or check an alternate slot's drawing against the footprint. See §3.
- [ ] **SOM supply:** use the ICOP VEX-SOM. Get a confirmed quote and lead time from ICOP or WDL. Also ask about long-term supply, which DRAM it uses, and last-time-buy notices. See §3.
- [ ] **U3 assembly check:** follow the ordering steps in §2 (paste openings, pin 1 photo, lead check, first-board inspection).
- [ ] **Prototype test:** one board with the 113SL bridge, tested with DOS/Win98 PCI cards.

### Hardware improvements (optional)

- [ ] **Drop optical and wire joystick B:** remove the optical jack (J38) and its buffer (U16), and wire U3 pins 67/64/69/62 to J22 pins 11/13/10/14 with small series resistors on the button lines. Turn optical off by default in the BIOS and set `EnableDSPSerialPort=0` in the Win98 driver. If optical is left on in software, U3 drives the joystick B pins.
  - **Schematic and board done 2026-12-31,** values from the CS4237B datasheet p. 103:

    | Signal | U3 pin | J22 pin | Parts |
    |---|---|---|---|
    | JBB1 (button 1) | 69 | 10 | R124 4.7k pull-up, C197 1 nF, R128 4.7k series |
    | JBB2 (button 2) | 62 | 14 | R127 4.7k pull-up, C194 1 nF, R129 4.7k series |
    | JBCX (X axis) | 67 | 11 | R126 2.2k series, C195 5.6 nF, R130 1k at the chip |
    | JBCY (Y axis) | 64 | 13 | R125 2.2k series, C196 5.6 nF |

  - **Safe with an older BIOS or driver (by calculation, not bench tested):** R128–R130 are our addition, not in the datasheet. If software turns the serial port on (SPE = 1), U3 drives pins 62, 67 and 69. The resistors limit that to about 1.1 mA on the buttons and 5 mA peak on pin 67. Joystick B stops working until the setting is turned off, but the outputs stay well inside their ±50 mA limit.
  - **Joystick A:** R131/R132 (4.7k) added in series with the buttons, matching joystick B.
  - **MIDI out (J22 pin 12):** buffer U18 (74LVC1G17, Schmitt-trigger input) with R134 220 Ω. Pin 12 can stay shorted to ground or 5 V, as on old joysticks and splitters (23 mA expected, 25.1 mA and 132 mW worst case). **R134 must be 1206.** R135 (2.2k) pulls the buffer input up to 5 V, because U3 only guarantees 2.4 V high. The first choice, SN74LVC1G126 with 4.7k, did not guarantee a valid high with an unpowered Pi connected, and its input is not meant for slow edges.
  - **MIDI in (J22 pin 15):** R133 1k in series. R89 stays on the connector side.
  - **Audio 5 V:** on Rev F, FB1 and FB2 get 5 V only through the optical jack's pin. They now have their own net, `+5V_AUDIO`, fed through R136 (0 Ω) from the same 5 V track Rev F uses.
  - **Timing parts:** the four 5.6 nF capacitors are now C0G 5% in 0603, and the four 2.2k resistors are 1%.
  - **Layout:** R128, R129, R130 and R133 near U3, R131/R132 by J22, and U18, C198, R134 and R135 just past J41. JBB2 runs over ground for its whole length, because SideWinder 3-bit mode uses it for data. New parts stay about 2 mm or more from U3's pads, for hand soldering.
  - **SideWinder:** Rev F connects only pins 2, 3, 6, 7, 12 and 15, so it has only proved the mode with one data line. The mode with three data lines is new on Rev G and needs its own test.
  - **Measure on Rev F, probe only.** No parts are removed or changed. Put a 50k or 100k resistor between J22 pins 1 and 3 and scope J22 pin 3, which reaches U3 pin 68 through R92 (2.2k). Record the voltage at rest, the discharge, the lowest voltage and the switching voltage at all four speeds. An earlier note said near 0 V at rest proves R130 is fine. That was too strong; the discharge length and lowest voltage matter too.
  - **Decide R130 on the Rev G prototype.** Compare 1k with 0 Ω by changing only R130. No trace is cut, and the same capacitor (C195) stays in place for both, because a different 5% capacitor would hide the effect. Use 0 Ω, 50k and 100k test resistors, and follow the SPE rules in the next point. Keep 1k if the shift is the same within 1 µs at all three and quick repeated reads match slow ones. Otherwise try 470 Ω. Calculated effect of 1k: readings 4.5–5.6 µs shorter, full discharge up to 28 µs instead of 2.6 µs.
  - **SPE must stay off for the whole 0 Ω comparison, including during startup.** SPE is bit D1 of sound chip register I16. Clearing CSPE alone is not enough, because it only changes the output format.
    - Use a test BIOS that cannot turn SPE on. The released BIOS turns it on at every boot by default, so it must not be used while R130 is 0 Ω.
    - Prove it first with R130 still at 1k: scope J22 pins 10, 11 and 14 from power-on until DOS is up, over 5 cold boots and once with the BIOS settings at their defaults. No clocks or data may appear.
    - Use cold boots and plain DOS only. A warm reboot does not reset the chip. Keep Windows 98 and its driver out of this test.
    - Refit 1k before testing older BIOS versions, S/PDIF, or any driver that could turn the serial port on.
  - **Test on the Rev G prototype (nothing below has been tested yet):**
    - **F7 overload, with a current-limited setup only.** Never short the 5 V pin to ground with an ATX supply connected. F7 is rated 6 V and 40 A maximum fault current.
      - Loose fuses first: bench supply at 5.0 V, limited to 8 A, through a 0.33 Ω 50 W resistor. It must hold 1 A for 15 minutes, trip at 2 A, trip within 0.1 s at 8 A (stop after 1 second), and read 0.30 Ω or less an hour later.
      - Then on the board: an electronic load at 2.5 A through a 1 Ω 25 W resistor, from J22 pin 1 to pin 4, for 60 seconds at most. F7 must trip, the main 5 V must stay at 4.75 V or more, and the port must recover after cooling.
      - Also measure the unpowered resistance from J1's 5 V, through F7 and J22, back to ground. An estimate puts a dead short right at the connector close to 40 A. At least 0.131 Ω in total keeps it within the rating.
    - Shared `MIDI_OUT` line at the inputs of U18 and U19 (pin 2): low under 0.8 V, preferably under 0.5 V, and high over 3.4 V. U19 sets the low limit because it runs from 3.3 V.
    - Pi MIDI level at J24 pin 10 with a Pi Zero 2 W and a Pi 4: low under 0.8 V, high over 2.0 V, never above the Pi's 3.3 V.
    - Pi power-up, power-down, and Pi fitted but unpowered, all while MIDI is being sent. With no Pi, `/PI_3V3` should be 0.1 V or less.
    - MIDI out through a passive cable into an older synth, and through an active adapter. R134 stays at 220 Ω, which gives about 3.9 mA (calculated) in a passive cable. The MIDI standard is built around 5 mA.
    - MIDI out shorted to ground and to 5 V for an hour each. Do this only on Rev G; Rev F has no protection on that pin.
  - **Windows 98 driver, still to change:** `EnableDSPSerialPort` is 4 in `CWDAUDIO.INF` and must be 0 on Rev G.
  - Part numbers R124–R127 and C194 match the `batch3/rev.g` branch.
- [x] **Line-out amplifier (drawn 2026-12-31, not built):** U3's line out is about 1 V RMS and rated for loads of 10 kΩ or more, so headphones were quiet and lost bass. Rev G adds a stereo headphone amp between U3 and the jack (J14).
  - **Chip:** U20, TI TPA6138A2PWR (LCSC C183097, TSSOP-14 with visible leads, so it can be hand-soldered). Stock on 2026-12-31: 2,764 at JLCPCB (Extended part), about $0.41 each. It replaces the earlier candidate MAX97220A, which had only 64 in stock and comes in a small leadless package. The DRV632 has the same pinout but is **not** a substitute: it needs a load of 600 Ω or more.
  - **Gain:** 2x (+6 dB), up to about 2 V RMS into a line input or powered speakers. Set by R141/R139 and R142/R140. The chip is rated 40 mW into 32 Ω; the 15 Ω output resistors (R143, R144) take part of that. It is for headphones and powered speakers, not passive speakers.
  - **Supply:** its own 3.3 V regulator, U21 (MIC5219-3.3YM5, already used elsewhere on the board), fed from `/+5V_AUDIO`.
  - **Pops:** held muted for about 1–2 s at power-on (R147, C210) and muted when 5 V falls below about 3.9 V (R145, R146).
  - **Layout (moved 2027-01-01):** U20 and its small parts sit just below jumpers J39/J40, about 17 mm from the mounting hole ring. The first spot, between the audio jack and the hole, left only 0.8 mm. Everything still sits over the analog ground. The input, feedback and charge-pump tracks are short and on the top side only. U3's line-out tracks to the amp are also top side only. The outputs run about 50 mm to the jack, with C208 and C209 next to it. The 5 V, +12 V and -12 V tracks on the back pass under or near the amp, with both inner ground layers in between. The CD audio and internal MIDI tracks were re-routed around it. C33 and C34 are now the amp's input capacitors. C35 and C36 moved close to U3's outputs, as its datasheet asks.
  - **Labels:** R148 is the only amp part without a printed label. Use the fabrication layer or a parts map to find it.
  - **To test on the prototype:** noise floor with and without the Pi and AGP card, and during disk activity, level and bass into 32 Ω headphones, no loud pop at power on and off, channels not swapped, and no damage from a plug pulled out while playing.
- [x] **Game port spacing (drawn 2026-12-31, not built):** J22 moved 4 mm toward the audio jack. The gap to the serial port (J8) is now about 4.2 mm (was 0.2 mm), measured between the connector outlines on the board. J8 stays. **Rev F rear I/O plates no longer fit the game port.** Check the gap with real plugs in both connectors on the prototype.
- [ ] **PCIe impedance and length re-route:** target 100 Ω differential and match each pair within about 0.13 mm. Optionally fix the REFCLK polarity at the same time. This is the biggest job; it improves margin rather than fixing a fault.
- [x] **Strengthen the 5 V distribution:** 1 oz inner copper chosen for Rev G (§1 change 10). Widening the In2 trunk is optional extra margin. Check the trunk temperature on the Rev G prototype under heavy load. See §2 "Power rail capacity".
- [ ] **On-board −12 V generation,** so the board works with supplies that lack −12 V. Otherwise leave it as is.

### Housekeeping

- [x] **OPL3 module library cleanup.** Done 2026-12-31: ERC 444 → 0, DRC 151 → 8.
- [x] **Rename the backwards PCIe net labels** (`/PE0_CLK±`, `/PE0_TX±`). Done 2026-12-31.
- [ ] **Update F1–F7 and U5 from KiCad 10 libraries** to clear 8 DRC warnings. Only the outlines change.

### Research only

- [ ] **Extra IRQ lines for the CS4237B:** IRQ10, 11, 12 and 15 are on unused SOM pins (IRQ12 is normally the PS/2 mouse). No second DMA channel exists. Would need board wiring plus BIOS changes. See §2.

---

## 5. Shelved

These are not planned for now.

- **Full joystick B support.** The simple plan was to wire CS4237B pins 69/62/64 to DA15 pins 10/14/13 and add a jumper choosing between optical and joystick B. Shelved 2026-12-13. Wanted again as of 2026-12-31, with optical dropped; see §4.
- **CS4237B S/PDIF / joystick 4-way jumper** (see §2). Shelved 2026-12-13.
- **ESD protection** on USB, PS/2, serial, game port and audio. Shelved 2026-12-13. The research is kept in §3. The GD75232 serial chip is the weakest point (1.5 kV HBM).

---

## 6. Reference documents

- [LOTES ABA-JAK-027-K24 audio jack (J14) datasheet](https://www.lcsc.com/datasheet/lcsc_datasheet_2012020336_LOTES-ABA-JAK-027-K24_C962118.pdf)

- [PI7C9X118SL datasheet](https://www.diodes.com/assets/Datasheets/PI7C9X118SL.pdf)
- [PI7C9X113SL datasheet](https://www.diodes.com/assets/Datasheets/PI7C9X113SL.pdf)
- [PI7C9X111SL datasheet](https://www.diodes.com/assets/Datasheets/PI7C9X111SL.pdf)
- [DMP SOM-128-EX schematic](https://static.chipdip.ru/lib/164/DOC001164932.pdf)
- [Digi-Key PI7C9X113SLFDEX (tape and reel)](https://www.digikey.com/en/products/detail/diodes-incorporated/PI7C9X113SLFDEX/7353540)
- [ICOP VEX-SOM user manual Rev 2.0 (pinout)](https://www.contradata.it/wp-content/uploads/2024/09/user-manual-vex-som-rev2-0.pdf)
- [ICOP eShop VEX-SOM](https://icop-shop.com/product/vex-som/)
- [WDL Systems VEX-SOM](https://www.wdlsystems.com/ICOP-VEX-SOM-Vortex86EX-128pin-CPU-Module-128MB-DDR3)
- [Vortex86EX chip page](https://www.vortex86.com/products/Vortex86EX)
- CS4237B datasheet: Cirrus Logic DS213PP4

---

## 7. t3hbeowulf's `batch3/rev.g` branch (checked 2026-12-31, commit `b69a2db`)

Compared by netlist, board copper and KiCad DRC against Rev E, Rev F and our Rev G.

**What changed there**

| Area | Change |
|---|---|
| Mono audio | Same board copper fix as ours: audio only on J14 pads 2/5, 6/9 and 10/13. |
| Game port | Second joystick added: R124–R127 and C191–C194, with the existing game port passives moved and re-routed. Marked WIP. |
| OPL3 module | TL074 → MCP6094 (U9 is MCP6024). R2/3, R7/8, R12/13, R17/18, R22/23, R27/28: 6.8 kΩ → 100 kΩ. |
| Silkscreen | New Pi Zero 2 mounting text. |

**Problems found**

1. **The schematic is an edited Rev E; the board is Rev F.** DRC reports 134 schematic/board mismatches. The schematic lacks Rev F's R122/R123, J13, 9-pin J42 and J17 shield ground, and still has Rev E's FB8, FB9 and J25. "Update PCB from Schematic" would undo Rev F changes.
2. **J14 in the schematic uses two wrong pins:** LMIC on 3 and LOUT on 7, which are switch pins. The board copper uses 2 and 6, which is right.
3. **The board outline is missing.** Footprint `OUTLINE1` (edge and breakaway frame) was deleted, so the board can't be fabricated.
4. **OPL3 resistors are 100 kΩ; ours are 100 Ω.** They feed 8.2 kΩ to ground, so 100 kΩ passes about 8% of the signal, against 55% originally and 99% with 100 Ω (no external load). **Decided 2026-12-31: 100 Ω is correct, so we use ours.**
5. **Joystick 2 is unfinished.** JBCX never reaches U3 pin 67, which still drives S/PDIF. JBCY and JBB1 stop short of U3 pins 64 and 69. One VCC track is also open.
6. **Mixed op-amps:** five MCP6094 and one MCP6024.

**Clashes with our Rev G:** C191–C193 are used by both for different parts. The game port is on our shelved list but is in that branch.

**Another upstream branch** (2026-09-18) wires JBCX to U3 pin 67 by disconnecting optical out. Schematic only, not merged into `batch3/rev.g`.
