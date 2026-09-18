# **Engineering Analysis and Hardware Implementation Strategy for Simultaneous OPL3, Quad-Axis Gameport, and Optical S/PDIF Integration on the CS4237B Platform**

The Cirrus Logic CS4237B CrystalClear Advanced Audio System represents a pinnacle of highly integrated ISA-bus audio controllers, offering a sophisticated blend of legacy compatibility and advanced digital audio features.1 For hardware designers and systems engineers, the objective of achieving simultaneous operation of an external Yamaha OPL3 FM synthesizer, a complete four-axis and four-button gameport, and a consumer-grade S/PDIF optical output requires a profound mastery of the chip’s multiplexing architecture and internal register state machine.1 This technical report provides a comprehensive blueprint for the integration of these features, navigating the significant pin-sharing conflicts inherent in the 100-pin TQFP package while maintaining electrical and signal integrity across the analog and digital domains.1

The architectural backbone of the CS4237B is centered around its ability to support six distinct logical devices through a single ISA interface, utilizing Plug-and-Play (PnP) or direct configuration via the SLAM method.1 The core challenge in the current design goal is the overlapping functionality of the joystick and digital serial port interfaces. By default, the CS4237B multiplexes the pins for the second joystick (Joystick B) with the DSP serial port signals required for S/PDIF transmission.1 However, the inclusion of a specialized configuration bit known as the Serial Port Switch (SPS) provides a hardware mechanism to relocate these digital signals to the external peripheral port data bus, thereby freeing the joystick pins for their intended analog and digital input functions.1

## **Architectural Overview and Logical Device Management**

The CS4237B functions as a gateway between the ISA bus and various audio sub-systems. It is structured as a collection of physical devices grouped into logical units that the host operating system can address and configure independently.1 Understanding these logical divisions is essential for creating a conflict-free hardware environment.

| Logical Device | Functional Assignment | I/O Range and Standard Resources |
| :---- | :---- | :---- |
| Logical Device 0 | WSS Codec, SBPro Interface, FM Synthesis | WSSbase (534h), SBbase (220h), SYNbase (388h) 1 |
| Logical Device 1 | Game Port Interface | GAMEbase (200h) 1 |
| Logical Device 2 | Control Interface | CTRLbase (120h) 1 |
| Logical Device 3 | MPU-401 MIDI Interface | MPUbase (330h) 1 |
| Logical Device 4 | IDE CD-ROM Interface | CDbase / ACDbase 1 |
| Logical Device 5 | Modem Interface | COMbase 1 |

Logical Device 0 is the most complex, as it encapsulates the Windows Sound System (WSS) registers, the Sound Blaster Pro compatibility registers, and the synthesis engine.1 In the context of the user request, the FM synthesis engine within Logical Device 0 will be redirected to the external peripheral port to drive the OPL3 hardware.1 Logical Device 1 will handle the quad-axis gameport requirements, while Logical Device 2 will manage the global configuration bits necessary to enable the S/PDIF relocation via the SPS mechanism.1

The chip’s ISA interface supports 8-bit parallel I/O and DMA transfers, with full compatibility for 3.3V or 5V bus operation.1 This flexibility allows the CS4237B to be integrated into a wide variety of motherboard and add-in card designs.1 On power-up, the device requires a RESDRV signal to initialize its internal configuration state, after which it remains isolated from the bus until activated via the PnP sequence or the Crystal initiation key.1

## **External OPL3 Synthesis Integration and Signal Routing**

The Yamaha OPL3 (YMF262) remains the definitive hardware standard for FM synthesis in vintage computing and high-fidelity retro-audio applications.6 Integrating this external component into the CS4237B schematic requires leveraging the chip’s External Peripheral Port, which provides the necessary control signals and data buffering.1

### **Digital Interface for External FM**

The CS4237B provides a dedicated Synthesizer Chip Select (SCS\#) on Pin 9\.1 In a simultaneous configuration, this pin serves as the primary enable signal for the YMF262. Whenever the host CPU issues an I/O write or read to the SYNbase address (standardized at 388h) or the Sound Blaster FM register offsets (220h and 228h ranges), the CS4237B logic asserts the SCS\# pin low.1

The OPL3 data bus (D0-D7) must be connected to the CS4237B peripheral data bus pins XD0-XD7.1 This ensures that the synthesizer only receives data during authorized peripheral port access cycles, preventing bus contention on the primary ISA bus.1 Furthermore, the address lines A0 and A1 of the YMF262 are driven by the CS4237B external address pins XA0 (Pin 14\) and XA1 (Pin 13).1 To support the extended register range of the OPL3, the XA2 pin can also be enabled by setting the peripheral port address range to eight bytes in Hardware Configuration Byte 17\.1

| OPL3 Pin | CS4237B Signal | CS4237B Pin Number | Logic Description |
| :---- | :---- | :---- | :---- |
| D0-D7 | XD0-XD7 | 8, 7, 6, 5, 4, 3, 2, 1 | Bi-directional peripheral data bus 1 |
| A0 | XA0 | 14 | Address bit 0 for register selection 1 |
| A1 | XA1 | 13 | Address bit 1 for bank selection 1 |
| CS\# | SCS\# | 9 | Synthesizer Chip Select (Active Low) 1 |
| RD\# | XIOR\# | 10 | External Read Strobe 1 |
| WR\# | XIOW\# | 11 | External Write Strobe 1 |
| IC\# | BRESET\# | 15 | Buffered System Reset 1 |

The timing relationship between these signals is critical. The CS4237B generates XIOR\# and XIOW\# strobes by mirroring the ISA bus command signals whenever a valid synthesizer chip select is active.1 This ensures that the OPL3 receives clean, synchronized signals that meet its specific timing requirements.9

### **Analog Path and Mixing Logic**

Since the OPL3 is an external digital component, its output must be converted back to the analog domain via a paired DAC, typically the YAC512, before it can be processed by the CS4237B mixer.7 The analog output from the OPL3 DAC stage must be filtered and then routed to the CS4237B analog inputs.9 To maintain maximum compatibility with Sound Blaster software, the OPL3 analog signal should be connected to the LINE inputs (Pin 87 for LLINE and Pin 86 for RLINE).1

Within the CS4237B's internal mixer, the LINE inputs are managed by registers I18 (Left) and I19 (Right).1 To ensure the OPL3 functions correctly within the Sound Blaster ecosystem, the designer should enable the Internal FM Remap (FMRM) bit in register X4.1 When FMRM is set and the internal FM engine is disabled (IFM=0), the chip intelligently maps volume commands intended for the synthesis engine to the analog LINE input gain stages.1 This creates a seamless software experience where standard DOS games can control the OPL3 volume through their internal MIDI mixers.6

## **Implementation of the Quad-Axis and Quad-Button Gameport**

The gameport interface on the CS4237B supports a dual-joystick configuration, totaling four analog axes and four digital buttons.1 Each axis is managed through a timing-based resistive-capacitive (RC) discharge circuit, while the buttons are simple digital inputs with pull-up resistors.1

### **Axis Polling and Timer Mechanics**

The Game Port logical device (Logical Device 1\) occupies eight I/O locations, typically starting at 200h.1 When the host software writes any value to the GAMEbase address, it triggers four internal timers within the CS4237B.1 These timers correspond to the four axis pins: JACX, JACY, JBCX, and JBCY.1

The duration for which each axis bit remains high in the status register is determined by the external resistance of the joystick potentiometer and a fixed capacitor value on the PCB.1 For standard compatibility, the reference design specifies a 2.2kΩ series resistor and a 5600pF capacitor to ground for each coordinate pin.1 This creates a predictable timing constant that software can poll to determine the joystick's physical position.4 To further improve efficiency, the CS4237B includes a "Digital Assist" mode, which uses internal hardware counters to measure the pulse widths, thereby reducing the CPU cycles required for joystick tracking in high-performance Windows environments.4

### **Button Logic and Debouncing**

The four button inputs (JAB1, JAB2, JBB1, JBB2) are active-low signals.1 In their idle state, they are pulled high to 5V via 4.7kΩ resistors.1 When a button is pressed on the joystick, it shorts the pin to ground, and the corresponding bit in the Game Port status register transitions to 0\.1 To prevent erratic inputs from mechanical switch contact bounce, the reference design includes 1000pF capacitors on each button line, providing a hardware-level debounce period.1

| Axis/Button | CS4237B Pin Name | Pin Number | 15-Pin D-Sub Pin |
| :---- | :---- | :---- | :---- |
| Joystick A, X | JACX | 68 | 3 |
| Joystick A, Y | JACY | 63 | 6 |
| Joystick A, B1 | JAB1 | 70 | 2 |
| Joystick A, B2 | JAB2 | 61 | 7 |
| Joystick B, X | JBCX | 67 | 11 |
| Joystick B, Y | JBCY | 64 | 13 |
| Joystick B, B1 | JBB1 | 69 | 10 |
| Joystick B, B2 | JBB2 | 62 | 14 |

The simultaneous requirement specified by the user introduces a critical design hurdle: Pins 67, 64, 69, and 62 are multifunctional.1 By default, these pins are used for Joystick B, but they are also the primary pins for the DSP serial port used to output S/PDIF audio.2 Resolving this conflict is the cornerstone of the tri-feature integration strategy.

## **Solving Pin Multiplexing Conflicts via the SPS Mechanism**

The CS4237B architecture allows for the relocation of the digital audio serial port from the joystick pins to the peripheral data bus through the Serial Port Switch (SPS) configuration bit.1 This relocation is the only way to satisfy the requirement for four-axis control and S/PDIF output at the same time.4

### **Relocating the DSP Serial Port**

The SPS bit is found in Hardware Configuration Byte 8 and register C8.1 When SPS is set to 1, and the Serial Port Enable (SPE) bit in register I16 is set to 1, the following signal migration occurs:

1. **SDOUT (Serial Data Out):** Moves from Pin 67 to Pin 5 (XD3).  
2. **SDIN (Serial Data In):** Moves from Pin 64 to Pin 6 (XD2).  
3. **FSYNC (Frame Sync):** Moves from Pin 69 to Pin 4 (XD4).  
4. **SCLK (Serial Clock):** Moves from Pin 62 to Pin 7 (XD1).

By enabling SPS, Pins 67, 64, 69, and 62 revert to their analog and digital input roles for Joystick B.1 This allows the designer to wire the complete 15-pin Game Port connector as per standard specifications while obtaining the digital audio stream from the peripheral bus instead.1

### **Interaction with the External OPL3**

A secondary concern arises when relocating SDOUT to the XD bus: Pin 5 (XD3) is already part of the data bus used for the OPL3.1 However, the CS4237B manages this through its internal peripheral port logic. When the SPS bit is enabled, the chip is designed to automatically disable the ISA bus drivers during peripheral port reads, allowing the digital audio signals to coexist on the XD bus.1

From a hardware schematic perspective, the OPL3 data bus remains connected to XD0-XD7, and the S/PDIF transmitter circuitry is simply tapped off Pin 5 (XD3).1 Since SDOUT is a continuous output signal when S/PDIF is active, the OPL3 will ignore activity on the data line as long as its SCS\# pin is inactive (pulled high).1 The OPL3 only samples or drives the XD bus when SCS\# and XIOW\#/XIOR\# are asserted simultaneously, at which point the S/PDIF signal on XD3 acts as a temporary data bit for that specific bus cycle.9

## **S/PDIF Optical Output Architecture and Circuitry**

The S/PDIF output on the CS4237B follows the IEC-958 consumer digital standard, transmitting 16-bit PCM audio at a fixed sample rate of 44.1 kHz.1 Achieving a high-quality optical output requires converting the TTL-level signal from the SDOUT pin into an optical pulse suitable for fiber optic transmission.14

### **Digital Audio Formatting and Register Control**

To activate the S/PDIF stream, the firmware or initialization software must correctly program the Control Indirect registers.1

* **Register C4 (Consumer Serial Port Enable):** Setting the CSPE bit (Bit 7\) is mandatory.1 This bit switches the SDOUT output format from raw DSP frames to the standard IEC-958 sub-frame structure, including the required preambles and parity bits.1  
* **Register C3 (3D Enable):** The 3DSO bit (Bit 5\) selects the digital source for the S/PDIF stream.1 To include the OPL3 audio in the digital output, 3DSO should be set to 1\. This routes the audio from the digital mixer (which includes digitized analog inputs like LINE) to the S/PDIF output.1  
* **Registers C5 and C6 (Channel Status):** These registers define the metadata for the digital stream, including the sampling frequency (set to 44.1 kHz), the category code (usually 00h for General), and the copyright status (SCMS management).1

The S/PDIF output on the CS4237B is inherently jitter-sensitive because the SCLK and FSYNC signals are derived from the master 16.9344 MHz crystal.1 To ensure maximum stability, the board layout must place the crystal as close as possible to Pins 99 and 100, with a solid ground plane underneath to minimize phase noise.1

### **Optical Output Schematic Design**

The TTL signal from Pin 5 (XD3, once SPS=1) is not strong enough to drive an optical transmitter directly.15 An external buffer is required to provide the necessary current for the LED within the optical module.15

A common and highly effective circuit uses a 74HC04 hex inverter IC.15 By cascading two inverter stages, the signal is both cleaned and current-boosted while maintaining the original polarity of the S/PDIF stream.15 The output of the second buffer stage connects to a Toslink transmitter module, such as the Toshiba TOTX173 or TOTX193.14

The optical module itself is highly sensitive to power supply noise, which can manifest as audible "clicks" or "pops" in the digital stream due to data corruption.18 Therefore, the schematic should include a dedicated LC filter (47μH inductor and 10μF tantalum capacitor) for the 5V rail feeding the optical module.14 This isolates the sensitive optical transmission from the switching noise prevalent on the ISA bus.15

## **Detailed Hardware Configuration and EEPROM Programming**

The CS4237B relies on a 384-byte internal RAM buffer to store its hardware configuration and PnP resource data.1 In a custom circuit designed for simultaneous OPL3, quad-axis, and S/PDIF, this data must be meticulously crafted and stored in an external AT24C16 EEPROM.1

### **EEPROM Content for the Tri-Feature Design**

The EEPROM data is structured as 19 bytes of Hardware Configuration followed by the PnP ID strings and logical device descriptors.1 The following table details the mandatory configuration byte settings to enable the requested features.

| Byte Index | Register/Function | Required Bit Settings and Hex Value |
| :---- | :---- | :---- |
| Byte 7 | Misc Configuration | VCEN=1 (Enable Master Volume) \-\> 0x80 1 |
| Byte 8 | Global Configuration | SPS=1, IFM=0, WTEN=0 \-\> 0x04 1 |
| Byte 9 | Code Base Byte | Must be 0x0B for CS4237B firmware 1 |
| Byte 17 | EPP Decode Length | Set to 0x08 to enable XA2 address line 1 |
| Byte 20 | IRQ C/D Selection | 0xB9 (Maps IRQC to 9, IRQD to 11\) 1 |
| Byte 22 | DMA A/B Selection | 0x10 (Maps DMAA to 0, DMAB to 1\) 1 |

Setting SPS=1 in Byte 8 is the "master switch" for this design.1 It simultaneously enables the quad-axis joystick by freeing pins 67, 64, 69, and 62 while relocating the S/PDIF source to the XD bus.1 Disabling IFM (Internal FM) ensures that the synthesizer logical device correctly targets the external SCS\# pin for the OPL3 hardware.5

### **The PnP Resource Data Block**

Beyond the hardware configuration, the EEPROM must define the resources for each logical device.1 For the OPL3 to work, Logical Device 0 must request an I/O range of 388h-38Bh.1 For the Game Port, Logical Device 1 must request I/O 200h-207h.1 The S/PDIF output does not require its own logical device but is controlled through the Control logical device (Logical Device 2), which typically sits at 120h.1

If the EEPROM is programmed correctly, the host BIOS will see the card as a single PnP device with multiple functions.1 In environments where PnP is not supported (such as pure DOS), the designer can use the SLAM method by sending the 32-byte Crystal initiation key to the PnP address 279h, followed by raw register writes to activate each logical device manually.1

## **Detailed Mixer Topology and Analog Integrity**

To provide high-quality audio through both the analog line-out and the optical S/PDIF-out, the designer must understand the CS4237B's "Mode 3" symmetric mixer.1 Mode 3 is enabled by setting the CMS1,0 bits in register I12 to 11\.1

### **Symmetrical Mixing of OPL3 Audio**

In Mode 3, the input multiplexer is replaced by a full symmetrical input mixer.1 This allows multiple analog sources (OPL3 via LINE, CD-Audio via AUX2, and Microphone) to be mixed simultaneously before being sent to the ADCs.1

For the OPL3 to be audible on the S/PDIF output, it must follow this path:

1. **Analog Input:** OPL3 analog signal enters LLINE/RLINE pins.1  
2. **Input Gain:** Controlled by Mode 3 registers X0 and X1 (Left/Right Alternate Volume) if remapping is active.1  
3. **ADC Path:** The signal is routed to the 16-bit Delta-Sigma ADCs.1  
4. **Digital Loopback:** The digitized audio is then mixed in the digital domain with WSS playback data.1  
5. **S/PDIF Serialization:** The combined digital signal is formatted into IEC-958 sub-frames and sent out through the SDOUT pin (relocated to XD3 via SPS).1

The CS4237B’s ADCs provide a 0.1 dB passband ripple and 74 dB stopband rejection, ensuring that the OPL3’s unique FM character is preserved through the digital conversion process.1

### **Grounding and Layout for Low Noise**

Given the presence of high-speed digital signals (ISA bus and S/PDIF) and sensitive analog components (OPL3 DAC and CS4237B inputs), a split ground plane strategy is strongly recommended.1 The digital ground plane should cover the ISA pins and the digital section of the CS4237B (Pins 41-60 and the peripheral port).1 The analog ground plane should be dedicated to the OPL3, its DAC, and the analog section of the CS4237B (Pins 72-89).1

These planes should be joined at a single "star point" directly under the CS4237B chip, typically near the AGND (Pin 80\) and DGND1 (Pin 46\) pins.1 This prevents digital ground return currents from inducing noise in the OPL3's analog signal path, which would otherwise degrade the SNR of the digital S/PDIF output.1

## **Software Driver Implementation and Control**

Simultaneous hardware functionality depends on software that respects the CS4237B’s non-standard configuration.6 In the DOS ecosystem, the "UNISOUND" tool is the preferred choice for this design.6

### **Initializing the Integrated Design**

UNISOUND must be used to initialize the card with the specific flags required for the relocated serial port and external synthesis.6

* **External Synth Flag:** The /XOFe flag tells UNISOUND to disable the internal FM and enable the SCS\# pin for the external OPL3.6  
* **Mixer Configuration:** UNISOUND can be scripted to set the LINE input volume to its maximum clean level (usually 75% or 90%) to ensure the OPL3 has a strong signal for the digital output.9  
* **S/PDIF Enable:** While UNISOUND handles the hardware, a secondary utility or custom TSR may be needed to ensure the CSPE bit in register C4 is enabled at boot time, as not all standard drivers default to digital output active.1

In Windows 95, the Crystal "WSS Codec" driver can be modified through the SYSTEM.INI or the registry to set the initialization parameters for SPS and CSPE.1 The driver also manages the "Digital Assist" for the gameport, ensuring that flight simulators and other four-axis peripherals function with high precision and low CPU utilization.4

## **Comprehensive Schematic Checklist and Design Blueprints**

The final circuit schematic must unify the OPL3, the 15-pin Game Port, and the Toslink transmitter into a cohesive design centered on the CS4237B.1

### **Pin-by-Pin Wiring Strategy for Simultaneous Operation**

To satisfy all three requirements concurrently, the schematic should follow this specific wiring map:

| Functional Block | Signal Path | Hardware Requirement |
| :---- | :---- | :---- |
| **OPL3 System** | YMF262 connected to XD0-7, XA0-1, SCS\#, and BRESET\#. Analog out to LLINE/RLINE. | Clock OPL3 at 14.318 MHz.9 |
| **Game Port A** | JACX/JACY axes and JAB1/JAB2 buttons to Pins 2, 3, 6, 7 of DB15. | 5.6nF caps on axes, 1nF on buttons.1 |
| **Game Port B** | JBCX/JBCY axes and JBB1/JBB2 buttons to Pins 10, 11, 13, 14 of DB15. | Freed by setting SPS=1.1 |
| **Optical S/PDIF** | XD3 pin connected to 74HC04 buffer, then to TOTX173 module. | Relocated via SPS=1. 47μH power filter.15 |

### **Power Distribution and Decoupling**

The CS4237B requires multiple power rails: VD1 for the ISA bus interface (3.3V or 5V), VDF1-4 for the digital core (5V), and VA for the analog section (5V).1 For a tri-feature design, electrical stability is paramount. Each VDF pin and the VA pin must have a 0.1μF ceramic decoupling capacitor placed within 2mm of the chip pin.1 The REFFLT pin (Pin 79), which filters the internal voltage reference for the ADCs and DACs, must have a dedicated 1.0μF (max) capacitor to analog ground; exceeding this value or allowing digital noise to couple into this pin will significantly degrade the audio quality of the OPL3 recording path.1

## **Conclusion of Engineering Blueprint**

Achieving the simultaneous use of an external OPL3, a quad-axis gameport, and S/PDIF optical out on the CS4237B is an exercise in strategic pin management and register configuration.1 By relocating the digital serial port to the XD bus via the SPS bit, the designer eliminates the primary conflict that would otherwise disable the second joystick axis.4 The use of the SCS\# pin provides a robust hardware link to the OPL3, while the symmetrical Mode 3 mixer ensures that the FM synthesis audio is correctly digitized and included in the high-fidelity optical stream.1

This design methodology not only satisfies the legacy requirements of DOS-era gaming but also provides a modern digital interface suitable for high-end audio receivers.18 The resulting circuit schematic represents a professional-grade implementation of the CS4237B multimedia system, maximizing the silicon's potential while providing a conflict-free hardware environment for the most demanding retro-computing applications.1

#### **Works cited**

> 1. CM4237b\_Reference\_design.pdf  
> 2. CS4237B sound chip \- might be losing access to 2 joystick pins under a particular configuration, help\! \- VOGONS, accessed April 28, 2026, [https://www.vogons.org/viewtopic.php?t=102607](https://www.vogons.org/viewtopic.php?t=102607)  
> 3. Cirrus Logic CS4237B-KQ Datasheet \- Octopart, accessed April 28, 2026, [https://octopart.com/datasheet/cirrus-logic/CS4237B-KQ](https://octopart.com/datasheet/cirrus-logic/CS4237B-KQ)  
> 4. US6405093B1 \- Signal amplitude control circuitry and methods \- Google Patents, accessed April 28, 2026, [https://patents.google.com/patent/US6405093B1/en](https://patents.google.com/patent/US6405093B1/en)  
> 5. US6373954B1 \- Single-chip audio circuitry, method, and systems using the same \- Google Patents, accessed April 28, 2026, [https://patents.google.com/patent/US6373954B1/en](https://patents.google.com/patent/US6373954B1/en)  
> 6. Orpheus Soundcard: a new DOS soundcard with SPDIF/OPL3/MPU support \- VOGONS, accessed April 28, 2026, [https://www.vogons.org/viewtopic.php?t=70682](https://www.vogons.org/viewtopic.php?t=70682)  
> 7. Using a CS4237b in conjunction with a YFM262 chip and EEPROM \- VOGONS, accessed April 28, 2026, [https://www.vogons.org/viewtopic.php?t=101348](https://www.vogons.org/viewtopic.php?t=101348)  
> 8. Adding an external YMF289 to the CS4237B. \- VOGONS, accessed April 28, 2026, [https://www.vogons.org/viewtopic.php?t=87139](https://www.vogons.org/viewtopic.php?t=87139)  
> 9. Using a CS4237b in conjunction with a YFM262 chip and EEPROM \- Page 2 \\ VOGONS, accessed April 28, 2026, [https://www.vogons.org/viewtopic.php?t=101348\&start=20](https://www.vogons.org/viewtopic.php?t=101348&start=20)  
> 10. Orpheus Soundcard: a new DOS soundcard with SPDIF/OPL3/MPU support \- VOGONS, accessed April 28, 2026, [https://www.vogons.org/viewtopic.php?t=70682\&start=240](https://www.vogons.org/viewtopic.php?t=70682&start=240)  
> 11. United States Patent (19) 11 Patent Number: 6,055,619 \- Googleapis.com, accessed April 28, 2026, [https://patentimages.storage.googleapis.com/dc/58/85/a264a709f8936f/US6055619.pdf](https://patentimages.storage.googleapis.com/dc/58/85/a264a709f8936f/US6055619.pdf)  
> 12. UNISOUND \- Universal ISA PnP Sound Card Driver for DOS v0.82a \- Page 25 \\ VOGONS, accessed April 28, 2026, [http://www.vogons.org/viewtopic.php?p=1056872](http://www.vogons.org/viewtopic.php?p=1056872)  
> 13. Nvarcher Digital Signal Output Optical Drive CD Buffer Board SPDIF Coaxial AES Balanced \- AliExpress, accessed April 28, 2026, [https://www.aliexpress.com/item/1005008275021321.html](https://www.aliexpress.com/item/1005008275021321.html)  
> 14. S/PDIF Output Circuit Design Guide | PDF | Series And Parallel Circuits | Microsoft Excel, accessed April 28, 2026, [https://www.scribd.com/document/465548113/Proyectos-de-Electronica-16](https://www.scribd.com/document/465548113/Proyectos-de-Electronica-16)  
> 15. SPDIF Optical to Co-Ax Converter \- GB Network Services, accessed April 28, 2026, [http://www.gbnetwork.co.uk/circuits/spdif/index.html](http://www.gbnetwork.co.uk/circuits/spdif/index.html)  
> 16. SPDIF Monitor Circuit \- EDN, accessed April 28, 2026, [https://www.edn.com/spdif-monitor/](https://www.edn.com/spdif-monitor/)  
> 17. Linux Sound Subsystem Documentation \- Fedora People, accessed April 28, 2026, [https://mchehab.fedorapeople.org/kernel\_docs\_latex/sound.pdf](https://mchehab.fedorapeople.org/kernel_docs_latex/sound.pdf)  
> 18. Coaxial SPDIF Buffer Board: The Ultimate Upgrade for Your Home Theater Audio Setup, accessed April 28, 2026, [https://www.aliexpress.com/s/wiki-ssr/article/coaxial-SPDIF-buffer-board](https://www.aliexpress.com/s/wiki-ssr/article/coaxial-SPDIF-buffer-board)  
> 19. High-Speed Logic Design with the 74HC04 Hex Inverter: Noise Immunity and ESD Protection \- IC Components, accessed April 28, 2026, [https://www.ic-components.com/blog/high-speed-logic-design-with-the-74hc04-hex-inverter-noise-immunity-and-esd-protection.jsp](https://www.ic-components.com/blog/high-speed-logic-design-with-the-74hc04-hex-inverter-noise-immunity-and-esd-protection.jsp)  
> 20. SNx4HC04 Hex Inverters datasheet (Rev. H) \- Texas Instruments, accessed April 28, 2026, [https://www.ti.com/lit/ds/symlink/sn74hc04.pdf](https://www.ti.com/lit/ds/symlink/sn74hc04.pdf)  
> 21. Fix SPDIF output to differential SPDIF clicks : r/CarAV \- Reddit, accessed April 28, 2026, [https://www.reddit.com/r/CarAV/comments/1jwk8ml/fix\_spdif\_output\_to\_differential\_spdif\_clicks/](https://www.reddit.com/r/CarAV/comments/1jwk8ml/fix_spdif_output_to_differential_spdif_clicks/)  
> 22. Orpheus Soundcard: a new DOS soundcard with SPDIF/OPL3/MPU support \- Page 14 \\ VOGONS, accessed April 28, 2026, [https://www.vogons.org/viewtopic.php?t=70682\&start=260](https://www.vogons.org/viewtopic.php?t=70682&start=260)  
> 23. ORPHINIT: New Init Software For The Orpheus Sound Card \- VOGONS, accessed April 28, 2026, [https://www.vogons.org/viewtopic.php?t=77492](https://www.vogons.org/viewtopic.php?t=77492)  
> 24. PC audio for luddites \- FlaterCo, accessed April 28, 2026, [https://flaterco.com/kb/audio/ISA/index.html](https://flaterco.com/kb/audio/ISA/index.html)