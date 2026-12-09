<p align="center">
  <img src="docs/images/banner.svg" alt="Pulse, a wearable haptic metronome" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-ATtiny1616-74c0fc?style=flat-square" alt="ATtiny1616">
  <img src="https://img.shields.io/badge/haptics-DRV2605L-b197fc?style=flat-square" alt="DRV2605L">
  <img src="https://img.shields.io/badge/PlatformIO-bare--metal-ffc078?style=flat-square" alt="PlatformIO">
  <img src="https://img.shields.io/badge/KiCad-10-8ce99a?style=flat-square" alt="KiCad 10">
  <img src="https://img.shields.io/badge/PCB-4%20layers-ff6b6b?style=flat-square" alt="4-layer PCB">
  <img src="https://img.shields.io/badge/license-MIT-e9ecef?style=flat-square" alt="MIT">
</p>

<p align="center">
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#using-it">Using it</a> ·
  <a href="#hardware">Hardware</a> ·
  <a href="#firmware">Firmware</a> ·
  <a href="#enclosure">Enclosure</a>
</p>

---

**Pulse** is a small wearable metronome that taps the beat on your skin instead of
clicking in your ear. It is made for musicians, dancers and anyone who needs to keep
tempo where a sound would be lost or would get in the way.

A linear resonant actuator (LRA) driven by a DRV2605L gives a short, sharp tick on
every beat. Three buttons set the tempo from 40 to 155 BPM, and five LEDs show it in
binary. The ATtiny1616 sleeps between beats, and the device charges through magnetic
pogo pins.

<table>
  <tr>
    <td width="50%"><img src="docs/images/case_iso.png" alt="Pulse enclosure"></td>
    <td width="50%"><img src="docs/images/pcb_iso.png" alt="Pulse PCB"></td>
  </tr>
  <tr>
    <td align="center"><sub>Enclosure, 35 × 42 × 8 mm</sub></td>
    <td align="center"><sub>PCB Rev 02, 28 × 30 mm</sub></td>
  </tr>
</table>

## Features

<table>
  <tr>
    <td width="50%" valign="top">

**Feel**
- Haptic tick: 12 ms burst at the LRA resonance (≈ 170 Hz), then active braking
- Overdriven for a crisp "tap" instead of a buzz
- 40–155 BPM in steps of 5, default 100

**Power**
- 1S LiPo 302025, runs straight from the cell
- MCP73831 charger, 30 mA, charge LED
- Magnetic pogo pin connector

</td>
    <td width="50%" valign="top">

**Electronics**
- ATtiny1616 at 4 MHz, RTC from the internal 32 kHz oscillator
- DRV2605L in real-time playback (RTP) mode over I²C
- 28 × 30 mm, 4-layer board, parts on one side

**Firmware**
- Bare-metal, register-level code, no Arduino core
- Event scheduler on the RTC, sleeps between events
- I²C is switched on only while it talks to the driver

</td>
  </tr>
</table>

## How it works

<p align="center">
  <img src="docs/images/system.svg" alt="Block diagram" width="100%">
</p>

Everything runs directly from the battery rail (3.0–4.2 V). The ATtiny1616, the DRV2605L
and the LEDs all work in that range, so there is no regulator and no quiescent current
lost in one. The MCU talks to the haptic driver over I²C (4.7 kΩ pull-ups), and the
driver produces the differential drive for the motor on its own.

## Using it

| Button | Pin | Action |
|---|---|---|
| **S1** | PC2 | Tempo −5 BPM |
| **S2** | PA2 | Start / stop |
| **S3** | PB2 | Tempo +5 BPM |

Changing the tempo or pressing start shows the tempo on the LEDs for half a second.
It is written in binary as BPM ÷ 5, with LED weights 5 · 10 · 20 · 40 · 80 from left
to right:

<p align="center">
  <img src="docs/images/bpm_display.svg" alt="Reading the BPM LEDs" width="90%">
</p>

The leftmost LED (D6) is separate: the charger drives it, and it stays on while the
battery is charging.

## Hardware

### Schematic

<p align="center">
  <a href="docs/images/schematic.svg"><img src="docs/images/schematic.svg" alt="Schematic" width="100%"></a>
</p>

One sheet in five blocks: LiPo charger, MCU power, MCU signals, LRA driver and connectors.
[PDF](docs/pulse_schematic.pdf) · KiCad source: [`electrical/metro.kicad_sch`](electrical/metro.kicad_sch)

### PCB

<table>
  <tr>
    <td width="50%"><img src="docs/images/pcb_top.png" alt="PCB top"></td>
    <td width="50%"><img src="docs/images/pcb_bottom.png" alt="PCB bottom"></td>
  </tr>
  <tr>
    <td align="center"><sub>Top: all components</sub></td>
    <td align="center"><sub>Bottom: LED windows and connector pads</sub></td>
  </tr>
</table>

| Parameter | Value |
|---|---|
| Size | 28 × 30 mm, U-shaped cut-out |
| Layers | 4, two inner planes |
| Thickness | 1.0 mm |
| Min track | 0.127 mm |
| Min via | 0.5 mm pad / 0.3 mm drill |
| Assembly | Single-sided, SMD |

The LEDs are reverse-mount parts: they sit on top and shine through windows in the board.

### Bill of materials

| Ref | Part | Function | LCSC |
|---|---|---|---|
| U1 | **ATTINY1616-MN** (VQFN-20) | Microcontroller | C507118 |
| U2 | **MCP73831T-2ACI/OT** | LiPo charger, 4.2 V | C424093 |
| U3 | **DRV2605LDGS** | Haptic driver for the LRA | C527464 |
| S1–S3 | Panasonic **EVQ-P7C01P** | Side-actuated buttons | C388883 |
| D1–D6 | Lite-On **LTST-C230KRKT** | Red LEDs, reverse-mount | C125107 |
| D7 | Schottky, SMA | Powers the board from the programmer | |
| R1–R5, R9 | 2.2 kΩ 0603 | LED current | |
| R6, R7 | 4.7 kΩ 0603 | I²C pull-ups | |
| R8 | 33 kΩ 0603 | Charge current, 1000 V / 33 kΩ ≈ 30 mA | |
| C1–C7 | 0603 | 1 µF ×3, 100 nF, 10 µF ×3 | |
| — | **VLV101040A** | LRA, 10 × 10 × 4 mm, ≈ 170 Hz | |
| — | LiPo **302025** | 1S cell, 3 × 20 × 25 mm | |

The files for ordering an assembled board are in [`electrical/production/`](electrical/production):
Gerbers and drill files (`Metro_2.zip`), BOM, pick-and-place positions and an IPC netlist.
The [interactive BOM](electrical/bom/ibom.html) helps with hand assembly.

### Connectors

| Ref | Pins | Goes to |
|---|---|---|
| J1 | +BATT, GND | LiPo cell |
| J2 | VBUS, GND | Pogo pins, 5 V for charging |
| J3 | MOTOR+, MOTOR− | LRA |
| J4 | UPDI, 3.3 V, GND | Programmer. 3.3 V feeds the board through D7, so it can be flashed without a battery |

<details>
<summary><b>ATtiny1616 pin map</b></summary>

| Pin | Port | Function |
|---|---|---|
| 19 | PA0 | UPDI |
| 1 | PA2 | S2, start / stop |
| 17 | PC2 | S1, tempo − |
| 12 | PB2 | S3, tempo + |
| 14 | PB0 | I²C SCL |
| 13 | PB1 | I²C SDA |
| 10 | PB4 | LED1 (D1), weight 5 |
| 9 | PB5 | LED2 (D2), weight 10 |
| 8 | PA7 | LED3 (D3), weight 20 |
| 7 | PA6 | LED4 (D4), weight 40 |
| 6 | PA5 | LED5 (D5), weight 80 |
| 20, 2, 5, 11, 15, 16, 18 | PA1, PA3, PA4, PB3, PC0, PC1, PC3 | Free, driven low with input buffers off |

LEDs are active low, buttons use the internal pull-ups.

</details>

## Firmware

PlatformIO project ([`src/`](src), [`include/`](include)) without the Arduino core:
the code works with the registers directly and has its own small I²C driver.

### Event loop

```mermaid
flowchart LR
    IRQ["RTC compare<br/>or button interrupt"] --> RUN["run due tasks"]
    RUN --> NEXT["set RTC compare<br/>to the nearest task"]
    NEXT --> Q{"anything<br/>scheduled?"}
    Q -- yes --> SB["STANDBY sleep<br/>RTC keeps running"]
    Q -- no --> PD["POWER-DOWN"]
    SB --> IRQ
    PD --> IRQ
```

All timing comes from the RTC, clocked by the internal 32.768 kHz oscillator and extended
to 32 bits in software. The work is split into small tasks, each with a due time:

| Task | When | Does |
|---|---|---|
| `TASK_PLAY` | every beat | reschedules itself, fires a haptic tick |
| `TASK_HAPTIC_STANDBY` | 12 ms after a tick | brakes the motor, puts the DRV2605L in standby |
| `TASK_HIDE_BPM` | 0.5 s after a press | turns the LEDs off |
| `TASK_PAUSE` | on stop | cancels playback, brakes the motor |
| `TASK_BTN_*_DEBOUNCE` | 60 ms after a press | re-arms the button interrupt once it is released |

### The tick

<p align="center">
  <img src="docs/images/haptic_pulse.svg" alt="Haptic pulse timing" width="100%">
</p>

The DRV2605L runs open-loop with auto-resonance off: this LRA has a wide bandwidth, and
the auto-resonance loop made the pulses uneven. The drive frequency is fixed at ≈ 170 Hz,
the clamp voltage is raised to ≈ 3.6 V peak (safe because each burst lasts only 12 ms),
and braking is set to 8× to stop the ring-down. The result feels like a tap, not a buzz.

### Building and flashing

You need [PlatformIO](https://platformio.org/) and a USB-UART adapter wired for
SerialUPDI to J4.

```bash
pio run                  # build
pio run -t fuses -v      # once on a new chip: 16 MHz oscillator, no BOD, no watchdog
pio run -t upload        # flash over UPDI
```

`upload_port` in [`platformio.ini`](platformio.ini) is set to `COM8`. Change it to your
adapter, for example `/dev/tty.usbserial-*` on macOS.

## Enclosure

<table>
  <tr>
    <td width="50%"><img src="docs/images/case_exploded.png" alt="Exploded enclosure"></td>
    <td width="50%"><img src="docs/images/case_bottom.png" alt="Enclosure from below"></td>
  </tr>
  <tr>
    <td align="center"><sub>Case, cover and three buttons</sub></td>
    <td align="center"><sub>Underside with the cover and strap channel</sub></td>
  </tr>
</table>

The enclosure has a case, a back cover and three button caps.
STEP: [`mechanical/Case.step`](mechanical/Case.step) ·
drawings of the [pogo connector](mechanical/Power%20Connector.PNG) and the
[LRA](mechanical/LRA%20VLV101040A.jpg).

| Print setting | Value |
|---|---|
| Printer | Bambu Lab A1 |
| Material | Matte white PLA |
| Bed | Smooth PEI |
| Nozzle | 0.2 mm |
| Layer height | 0.06 mm |
| Method | Each part printed separately (case, cover, buttons) |

## Repository structure

```
├── src/                      firmware: main.cpp, i2c.cpp
├── include/                  i2c.h
├── platformio.ini            build, upload and fuse settings
├── electrical/
│   ├── metro.kicad_*         KiCad project, schematic and PCB
│   ├── library/              custom symbols, footprints and 3D models
│   ├── production/           Gerbers, BOM, positions, netlist
│   ├── bom/ibom.html         interactive BOM
│   ├── datasheets/           datasheets for every part
│   └── references/           Microchip app notes and reference schematics
├── mechanical/               enclosure STEP, connector and motor drawings
└── docs/                     schematic PDF and pictures for this README
```

## License

Hardware, firmware and enclosure are released under the [MIT License](LICENSE).
