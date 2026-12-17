<div align="center">

# DEEP-C

**A pocket-sized 4-track polyphonic groovebox - a synthesizer, a hybrid drum machine and a step sequencer in one 20.8 mm thick hand-held.**

<p><img src="https://img.shields.io/badge/In%20progress%20-%20enclosure%20and%20internals%20assembled,%20awaiting%20final%20wiring-9a6700" alt="In progress - enclosure and internals assembled, awaiting final wiring" height="20"></p>

<p><img src="https://img.shields.io/badge/SAMD51-8250df" alt="SAMD51" height="20"> <img src="https://img.shields.io/badge/Synthesizer-8250df" alt="Synthesizer" height="20"> <img src="https://img.shields.io/badge/Sequencer-8250df" alt="Sequencer" height="20"> <img src="https://img.shields.io/badge/KiCad-8250df" alt="KiCad" height="20"> <img src="https://img.shields.io/badge/3D%20Printing-8250df" alt="3D Printing" height="20"> <img src="https://img.shields.io/badge/Firmware-8250df" alt="Firmware" height="20"> <img src="https://img.shields.io/badge/MIDI-8250df" alt="MIDI" height="20"></p>

<img src="photos/01-device-front.jpg" width="880" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids">

</div>

---

## At a glance

|  |  |
|---|---|
| **Focus** | Embedded firmware, electronics and mechanical design |
| **Started** | Not recorded |
| **Status** | In progress - enclosure and internals assembled, awaiting final wiring |
| **Core hardware** | Adafruit NeoTrellis M4 Express (ATSAMD51G19A), 2.42 inch SSD1309 OLED, dual 4x4 silicone NeoPixel keypad, MAX17048 fuel gauge, PAM8302A class-D amplifier, 2000 mAh LiPo |
| **Design tools** | KiCad 10, Python parametric CAD, OpenSCAD, Bambu Studio, C++ firmware, Python and Pygame emulator |
| **Scope** | Schematic capture, parametric enclosure design, firmware architecture, pixel art, hardware emulation and assembly |

## Overview

DEEP-C is a pocket-sized 4-track groovebox. It is a polyphonic synthesizer, a hybrid sampled and synthesised drum machine, and a polyrhythmic step sequencer in one hand-held instrument, built around a 120 MHz ARM Cortex-M4F and finished in a 20.8 mm printed enclosure that is 144 x 124 mm across.

The electronics are deliberately built from modules that are already well-characterised: a NeoTrellis M4 Express carries the controller, the 32 RGB pads and the stereo DAC, a bq25185 board does USB-C charging and 5 V boost, a MAX17048 watches the cell and a PAM8302A drives the internal speaker. The design work went into the enclosure that holds them, the power and audio integration between them, and the firmware that turns 32 rubber pads into an instrument.

The firmware is the larger half of the project. It runs a real-time 4-track synth with 21 synthesis engines, 16 punch-in master effects, 16 drum kits split between 4-bit ADPCM ROM and real-time synthesis, and a sequencer with per-track polyrhythm, ratchets, microtiming and per-step parameter locks. The display is an animated 1-bit interface with a different scene for every track and a hand-drawn set of sea-creature sprites in the sound browser.

Because the hardware was not finished when the firmware was written, the firmware was developed against a desktop emulator. The emulator compiles the exact production C++ classes into a native library and drives them from a Pygame chassis that reproduces the yellow enclosure, the silicone pad diffusers, the tilt slider and the switchable OLED phosphor, so the instrument could be built and verified without reflashing hardware on every change.

The enclosure itself is a three-part printed stack - a two-colour faceplate, a button grid with a stepped OLED bezel, and a combined chassis with a yellow rear skin - generated parametrically so that every clearance is a number rather than a guess. A matching marine carrying case with a TPU rim gasket and dual-density foam protects the unit in transit.

### Goals

- Build a complete four-track instrument that fits in a pocket and runs for hours on one charge.
- Keep the electronics on proven modules and spend the design effort on the enclosure, the power path, the audio stage and the firmware.
- Make the firmware developable without hardware, so it can be iterated and verified on the desktop.
- Give the instrument an identity of its own - the nautical theme runs through the artwork, the display scenes and the carrying case.

### Planning and design

The mechanical constraint came first. A 20.8 mm enclosure around a controller board, a 2000 mAh cell, an amplifier, a speaker and a display is not a case, it is a packing problem, and it had to be solved before the electronics could be laid out around it. The whole enclosure is generated from parameters, so the battery pocket, the display standoffs, the charger bay and the port cut-outs all stay consistent when any of them moves.

The second decision was to use the breakout boards as they are rather than redrawing them. Each one has mounting holes that are too small for M3 and components sitting exactly where a screw would want to go, so the fix was to clamp them on verified bare corners - taken from Adafruit's own published CAD - with offset button-head screws that miss every pad and every part on the board.

The third decision was the power switch. Putting a mechanical switch in series with the battery means its contact resistance is in the path of every NeoPixel peak and every speaker peak, so the switch only pulls the boost converter's enable pin low instead. The battery current path never sees the switch, and USB-C charging keeps working with the unit switched off.

The audio stage is where the most care went. The controller's audio jack is a 4-pole CTIA socket, but the switchable breakout that carries the output is a 3.5 mm TRS part, so a normal TRS pigtail bridges the unused microphone input to ground. That is harmless - the microphone bias network simply sinks about 1.65 mA - but only as long as the firmware never drives that pin as a digital output. With headphones out, the jack's normally-closed contacts feed a passive summing network that folds left and right into the amplifier; with headphones in, the same contacts open, the speaker is disconnected, and a 10 kΩ bleed resistor holds the amplifier input down so the unplugged state cannot buzz or pop.

The last decision was about how to work. The firmware was written against a desktop emulator that links the real production classes, which turned the display scenes, the sequencer and the effects into something that could be tuned at a desk instead of by reflashing a board.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Adafruit modules rather than a custom PCB | The controller, charger, fuel gauge and amplifier are all bought as breakout boards. That moves the risk away from a board that has to be designed, fabricated and brought up, and puts it into the enclosure and the wiring instead. |
| A 20.8 mm enclosure in three printed parts | The thickness is set by the cell and the controller board stacked together. Three parts let the faceplate be a fine 0.2 mm two-colour print for crisp branding while the structural core stays on a 0.4 mm nozzle, and every part prints support-free. |
| One USB-C port for charging, data and flashing | The charger's D+ and D- pads feed an internal micro-USB plug straight into the controller. One port on the case does all three jobs, so there is no second opening to seal. |
| The power switch pulls the boost enable pin low | Routing battery current through a mechanical switch puts its contact resistance in the path of every RGB and speaker peak. Switching the boost converter's enable line keeps the switch on a microamp load. |
| Passive summing with a switched jack | A switched 3.5 mm breakout disconnects the speaker the moment headphones are plugged in, and 1 k summing resistors fold stereo into the mono amplifier without any active mixing. |
| Four NVIC priority tiers | Audio DMA sits at priority 0, the millisecond timebase at 1, I2C at 3 and the synthesis block at 7. Display traffic and software DSP therefore cannot delay the audio refill and cause a dropout. |
| DMA-driven NeoPixels instead of the stock library | Bit-banging 32 WS2812 pixels needs about 960 microseconds with interrupts off, which is a third of an audio block. The stock SAMD51 library also reconfigures GCLK5 and breaks the PLL reference, so the driver was written against GCLK1 with three DMA descriptors toggling the output port. |
| Dirty-page OLED flushing | Sending the whole 1 KB framebuffer over I2C takes about 25 ms, which is nine times an audio block. The UI keeps a shadow copy and pushes at most one 128 byte page per loop pass. |
| Parametric CAD generated from Python | Every clearance, pocket and standoff is a parameter, so the fitment can be checked by re-running the generator rather than by eyeballing a mesh. The same generator emits the printable STLs and the multi-material renders. |
| Firmware developed against a desktop emulator | The emulator links the same C++ classes as the firmware, so the sequencer, the audio engine and the display can be exercised and iterated without flashing hardware on every change. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Adafruit NeoTrellis M4 Express | Controller - ATSAMD51G19A, 120 MHz Cortex-M4F, 32 RGB pads, stereo DAC, 8 MB QSPI flash | 1 |
| Adafruit 4x4 elastomer keypad | Silicone NeoPixel keypad, 15 mm pitch - one sequencer grid, one control grid | 2 |
| 2.42 inch SSD1309 OLED | 128 x 64 1-bit I2C display, 57.5 x 29.5 mm active area | 1 |
| Adafruit bq25185 charger with 5 V boost | USB-C charging, 5 V 1 A boost and D+/D- data breakout | 1 |
| Adafruit MAX17048 fuel gauge | LiPo monitor on the shared I2C bus at 0x36 | 1 |
| Adafruit PAM8302A | 2.5 W mono class-D amplifier, bridge-tied load into the internal speaker | 1 |
| LiPo cell | 3.7 V 2000 mAh, 60 x 36 x 7 mm, in the rear battery bay | 1 |
| Micro speaker | 1 W 8 ohm, front-firing behind the grille | 1 |
| Switched 3.5 mm breakout | Five-pin switched jack, normally closed to the speaker path | 1 |
| Micro rocker switch | Snap-in power switch wired to the boost converter enable pin | 1 |
| Printed enclosure | Three-part dual-nozzle PLA stack, 144 x 124 x 20.8 mm | 1 |
| Printed carrying case | Marine case with TPU rim gasket, steel-pinned latches and dual-density foam | 1 |

### Software and tools

| Tool | Category | What it was used for |
|---|---|---|
| KiCad 10 | EDA | Schematic capture. The design is captured as a four-sheet hierarchical schematic - power and charging, MCU and USB, I2C display and gauge, audio out and amplifier - checked with the ERC command line tool across the root sheet and all four sub-sheets with zero errors and zero warnings. |
| Python | 3D CAD and tooling | The parametric generators for the enclosure and the carrying case, and the Pygame chassis that drives the desktop emulator. |
| OpenSCAD | 3D CAD | The companion model of the enclosure geometry, used to cross-check the generated solids. |
| Bambu Studio | Fabrication | Slicing the multi-material parts for the X1C, including the AMS colour swaps that keep the yellow rear skin to four layers. |
| C++ | Firmware | The instrument itself - the sequencer, the audio engine, the display UI and the LED mapper, built for the SAMD51 with the ARM GCC toolchain and the Raspberry Pi Pico SDK. |
| Python and Pygame | Emulator | The desktop chassis that runs the production firmware classes natively, reproducing the enclosure, the pad diffusers, the tilt control and the switchable OLED phosphor. |
| 3D printing on a Bambu Lab X1C with AMS | Fabrication | The three enclosure parts, the reset plunger and the carrying case, all oriented to print without supports. |
| Soldering and hand assembly | Assembly | The internal harnesses - battery, charger, I2C daisy chain, the DAC pigtail and the bridge-tied speaker pair. |

### Build and testing

The enclosure is printed and assembled, the modules are fitted in their bays and the display and keypads are seated on the controller. The harness wiring and the firmware bring-up on hardware are still outstanding, so the photographs below are of the real device as it stands rather than a finished instrument.

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
</tr>
</table>
</div>

### Results

**What went well**

- Generating the enclosure parametrically turned fitment into arithmetic. Every clearance in the case is a dimension in the generator, so the battery pocket, the display standoffs and the port cut-outs stay consistent with each other instead of being nudged by hand.
- Clamping the breakout boards on verified bare corners, taken from Adafruit's own published CAD, meant the boards could be held without drilling them and without a screw head landing on a pad or a component.
- Switching the boost converter's enable pin rather than the battery kept the master switch off the high-current path, so it stays a small part and the voltage does not sag when the pads light up.
- Using a switched 3.5 mm jack meant the speaker mutes itself when headphones go in, with no extra switching electronics and no amplifier in the signal path.
- Building the desktop emulator around the production C++ classes meant the sequencer, the effects and the display scenes could be tuned and verified on the desk instead of by reflashing hardware on every change.
- The four-tier interrupt priority scheme and the DMA NeoPixel driver keep a 32-colour pad refresh from disturbing the audio clock, which is what makes the real-time synthesis deadlines reachable on a single core.

**What went wrong**

- The controller's audio socket is 4-pole CTIA, but the switchable breakout is a 3-pole TRS part. A standard TRS pigtail bridges the unused microphone input to ground, which is survivable but only because the firmware leaves that pin alone - it is a constraint the audio design has to keep honouring.
- The stock NeoPixel library for the SAMD51 reconfigures GCLK5 to 1 MHz, which breaks the PLL reference clocks that drive the CPU and the DAC. The fix was a DMA driver written directly against GCLK1 with three descriptors toggling the output port.
- Bit-banging 32 NeoPixels would need about 960 microseconds with interrupts disabled, which is a third of an audio block. Any approach that touches the timing had to be DMA-driven instead.
- Pushing the whole 1 KB framebuffer to the display takes about 25 ms, nine times an audio block, so the UI had to be rebuilt around dirty-page flushing rather than a straight framebuffer write.
- The enclosure is only 20.8 mm thick, which left about 4.6 mm between the cell and the controller board and left very little room for the display's rear tabs, the wiring cavity and the port bodies at the same time.
- Every module in the case has to be held by screws that avoid its own mounting holes and its own components. On two of the boards there is no clean hole left to use, so the fix was offset perimeter clamping on bare corners.

**What I would change in the next iteration**

- Finish the harness wiring, fit the battery and fuel gauge, and bring the firmware up on the hardware itself rather than only in the emulator.
- Verify the audio path end to end on the device - the DAC stage, the switched jack and the passive summing network have been worked out on paper but not yet measured in the case.
- Surface the fuel gauge's reading in the UI. The telemetry is already on the shared I2C bus and the firmware copes with it being absent, but a low-battery warning would make the cell state visible while playing.
- Print and assemble the carrying case, then check that the egg-crate foam actually cradles the keycaps without pressing the switches underneath.
- Fit and test the reset plunger against the fitted switch - the anti-rattle geometry was designed against the CAD, not against the printed part.
- Re-check the 1-bit artwork set on the real OLED, which is much smaller and higher contrast than the emulator's panel.

### Full build gallery

The real device, the mechanical and electrical design, the firmware, and the hand-drawn 1-bit artwork set.

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-device-front.jpg" width="280" alt="The assembled DEEP-C seen from the front, showing the yellow faceplate with the DEEP-C lettering and submarine icon, the recessed OLED, the speaker grille and the two four-by-four silicone key grids"><br><sub>The finished faceplate</sub></td>
<td width="33%" align="center"><img src="photos/02-device-rear.jpg" width="280" alt="The rear of the enclosure, an unbroken yellow skin inside the dark grey perimeter bumper, with the paperclip reset aperture at the lower left"><br><sub>Rear skin</sub></td>
<td width="33%" align="center"><img src="photos/03-device-top.jpg" width="280" alt="The top edge of the finished unit, carrying the flush 3.5 mm audio jack, the power rocker and the USB-C port"><br><sub>Top edge</sub></td>
<td width="33%" align="center"><img src="photos/04-interior-modules.jpg" width="280" alt="The enclosure interior with the USB-C charger and boost board, the class-D amplifier, the fuel gauge, the audio jack and the LiPo cell sitting in their printed bays"><br><sub>Internals</sub></td>
<td width="33%" align="center"><img src="photos/05-interior-fitted.jpg" width="280" alt="The same interior with the OLED on its standoffs and both silicone keypads seated on the controller board, the display running the sonar sweep"><br><sub>Display and keypads fitted</sub></td>
<td width="33%" align="center"><img src="photos/06-assembled-model.png" width="280" alt="The assembled multi-material 3D model of the enclosure with the yellow faceplate and dark grey chassis"><br><sub>Assembled model</sub></td>
<td width="33%" align="center"><img src="photos/07-device-mockup.png" width="280" alt="Overall view of the finished device as a CAD render"><br><sub>Device mockup</sub></td>
<td width="33%" align="center"><img src="photos/08-exploded-enclosure.png" width="280" alt="Exploded CAD assembly showing the faceplate, the button grid and bezel, and the combined chassis and rear skin"><br><sub>Exploded assembly</sub></td>
<td width="33%" align="center"><img src="photos/09-print-cards.png" width="280" alt="Each printed part shown with its print orientation and nozzle assignment"><br><sub>Print cards</sub></td>
<td width="33%" align="center"><img src="photos/10-fitment-map.png" width="280" alt="Internal hardware fitment map, with the Z-height of every module inside the chassis"><br><sub>Fitment map</sub></td>
<td width="33%" align="center"><img src="photos/11-system-architecture.png" width="280" alt="System architecture and wiring overview across the four schematic sections"><br><sub>System architecture</sub></td>
<td width="33%" align="center"><img src="photos/12-power-charging.png" width="280" alt="Section 1: the LiPo, the MAX17048 fuel gauge, the bq25185 charger with its 5 V boost, and the power rocker wired to the enable pin"><br><sub>Power and charging</sub></td>
<td width="33%" align="center"><img src="photos/13-mcu-usb.png" width="280" alt="Section 2: the NeoTrellis M4 Express with the internal micro-USB plug carrying USB-C charging and data into the board"><br><sub>MCU and USB data</sub></td>
<td width="33%" align="center"><img src="photos/14-i2c-bus.png" width="280" alt="Section 3: the shared 400 kHz I2C bus running from the controller to the fuel gauge and on to the OLED"><br><sub>I2C display and gauge</sub></td>
<td width="33%" align="center"><img src="photos/15-audio-amp.png" width="280" alt="Section 4: the TRS pigtail, the switched 3.5 mm breakout, the passive stereo-to-mono summing network and the class-D amplifier"><br><sub>Audio out and amplifier</sub></td>
<td width="33%" align="center"><img src="photos/16-emu-overview.png" width="280" alt="The desktop emulator showing the four-track pattern overview"><br><sub>Emulator overview</sub></td>
<td width="33%" align="center"><img src="photos/17-emu-lead.png" width="280" alt="The emulator's lead sequencer view"><br><sub>Lead sequencer</sub></td>
<td width="33%" align="center"><img src="photos/18-emu-bass.png" width="280" alt="The emulator's bass view with the on-screen keyboard and root scale"><br><sub>Bass view</sub></td>
<td width="33%" align="center"><img src="photos/19-emu-drum.png" width="280" alt="The emulator's drum view, showing the per-voice step matrix"><br><sub>Drum step matrix</sub></td>
<td width="33%" align="center"><img src="photos/20-emu-boot.png" width="280" alt="The emulator's boot splash and sonar sweep"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/21-emu-minigame.png" width="280" alt="The ABYSS RUN mini-game running inside the emulator's display panel"><br><sub>ABYSS RUN</sub></td>
<td width="33%" align="center"><img src="photos/22-oled-overview.png" width="280" alt="The four-track pattern overview as drawn on the 128 by 64 OLED"><br><sub>Track overview</sub></td>
<td width="33%" align="center"><img src="photos/23-oled-lead.png" width="280" alt="The lead track scene, a submarine sonar display"><br><sub>Lead scene</sub></td>
<td width="33%" align="center"><img src="photos/24-oled-bass.png" width="280" alt="The bass track scene, an abyssal diver"><br><sub>Bass scene</sub></td>
<td width="33%" align="center"><img src="photos/25-oled-pad.png" width="280" alt="The pad track scene, a jellyfish reef"><br><sub>Pad scene</sub></td>
<td width="33%" align="center"><img src="photos/26-oled-drums.png" width="280" alt="The drum track scene, a submarine cockpit"><br><sub>Drum scene</sub></td>
<td width="33%" align="center"><img src="photos/27-oled-drum-kit.png" width="280" alt="The drum kit browser, listing the hybrid sampled and synthesised kits"><br><sub>Drum kit browser</sub></td>
<td width="33%" align="center"><img src="photos/28-oled-sound-select.png" width="280" alt="The sound browser, with the 1-bit marine creatures standing in for each engine"><br><sub>Sound browser</sub></td>
<td width="33%" align="center"><img src="photos/29-oled-fx.png" width="280" alt="The punch-in master effects overlay, with the active effect highlighted"><br><sub>Effects overlay</sub></td>
<td width="33%" align="center"><img src="photos/30-oled-minigame.png" width="280" alt="ABYSS RUN rendered natively in the OLED framebuffer"><br><sub>ABYSS RUN on the OLED</sub></td>
<td width="33%" align="center"><img src="photos/31-oled-boot.png" width="280" alt="The boot splash as it appears on the OLED"><br><sub>Boot splash</sub></td>
<td width="33%" align="center"><img src="photos/32-pelican-case.png" width="280" alt="The marine carrying case around the device, with its TPU rim gasket and cam latches"><br><sub>Carrying case</sub></td>
<td width="33%" align="center"><img src="photos/33-pelican-exploded.png" width="280" alt="Exploded view of the case: the lower tub, the upper lid and the two cam draw latches"><br><sub>Case parts</sub></td>
<td width="33%" align="center"><img src="photos/34-pelican-print-cards.png" width="280" alt="The case parts laid out for printing, with their bed orientation"><br><sub>Case print cards</sub></td>
<td width="33%" align="center"><img src="photos/35-idle-screensaver.gif" width="280" alt="The animated underwater screensaver that runs when the instrument is idle"><br><sub>Idle screensaver</sub></td>
<td width="33%" align="center"><img src="photos/36-art-angler.png" width="280" alt="The 1-bit anglerfish sprite"><br><sub>Angler</sub></td>
<td width="33%" align="center"><img src="photos/37-art-clam.png" width="280" alt="The 1-bit clam sprite"><br><sub>Clam</sub></td>
<td width="33%" align="center"><img src="photos/38-art-cthulu.png" width="280" alt="The 1-bit Cthulhu sprite"><br><sub>Cthulhu</sub></td>
<td width="33%" align="center"><img src="photos/39-art-jellyfish.png" width="280" alt="The 1-bit jellyfish sprite"><br><sub>Jellyfish</sub></td>
<td width="33%" align="center"><img src="photos/40-art-manta.png" width="280" alt="The 1-bit manta ray sprite"><br><sub>Manta ray</sub></td>
<td width="33%" align="center"><img src="photos/41-art-nautilus.png" width="280" alt="The 1-bit nautilus sprite"><br><sub>Nautilus</sub></td>
<td width="33%" align="center"><img src="photos/42-art-seahorse.png" width="280" alt="The 1-bit seahorse sprite"><br><sub>Seahorse</sub></td>
<td width="33%" align="center"><img src="photos/43-art-shark.png" width="280" alt="The 1-bit shark sprite"><br><sub>Shark</sub></td>
<td width="33%" align="center"><img src="photos/44-art-squid.png" width="280" alt="The 1-bit squid sprite"><br><sub>Squid</sub></td>
<td width="33%" align="center"><img src="photos/45-art-swordfish.png" width="280" alt="The 1-bit swordfish sprite"><br><sub>Swordfish</sub></td>
<td width="33%" align="center"><img src="photos/46-art-treasure.png" width="280" alt="The 1-bit treasure chest sprite"><br><sub>Treasure</sub></td>
<td width="33%" align="center"><img src="photos/47-art-turtle.png" width="280" alt="The 1-bit turtle sprite"><br><sub>Turtle</sub></td>
<td width="33%" align="center"><img src="photos/48-art-crab.png" width="280" alt="The 1-bit crab sprite"><br><sub>Crab</sub></td>
<td width="33%" align="center"><img src="photos/49-art-dolphin.png" width="280" alt="The 1-bit dolphin sprite"><br><sub>Dolphin</sub></td>
<td width="33%" align="center"><img src="photos/50-art-moray.png" width="280" alt="The 1-bit moray eel sprite"><br><sub>Moray eel</sub></td>
<td width="33%" align="center"><img src="photos/51-art-whale.png" width="280" alt="The 1-bit whale sprite"><br><sub>Whale</sub></td>
</tr>
</table>
</div>

### Credits and references

- **Adafruit NeoTrellis M4 Express** (#3938), **bq25185 USB-C charger with 5 V boost** (#6106), **MAX17048 fuel gauge** (#5580), **PAM8302A amplifier** (#2130), **4x4 elastomer keypad** (#1611) and the **3.7 V 2000 mAh LiPo** (#2011) - Adafruit open-source hardware. The bare-corner clamping coordinates were derived from Adafruit's published Eagle CAD files.
- **Adafruit NeoPixel and NeoTrellis M4 libraries** - the key matrix, the accelerometer interface and the QSPI flash filesystem build on them.
- **Raspberry Pi Pico SDK** and the **ATSAMD51** - the MCU platform and the DMA, timer and SERCOM peripherals the firmware is built on.
- The enclosure, the carrying case, the schematic, the firmware, the desktop emulator and the pixel art in this repository are my own work.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
