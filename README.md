<p align="center">
  <a href="https://zeroerrata.eu"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/zeroerrata-logo-dark.png">
    <img src="images/zeroerrata-logo.png" alt="ZeroErrata" height="56">
  </picture></a>
</p>

<h1 align="center">6-channel RTD shield for STM32 Nucleo-64</h1>

<p align="center"><b>Six PT100 / PT1000 sensors on an STM32 Nucleo-64: two 24-bit ADS124S08 converters, 2-, 3- and 4-wire, inputs protected against 24 V.</b></p>

<p align="center">
  <img alt="rev 1" src="https://img.shields.io/badge/release-rev%201-1f6feb">
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-314cb6">
  <img alt="CERN-OHL-P-2.0" src="https://img.shields.io/badge/licence-CERN--OHL--P--2.0-2ea44f">
  <img alt="2 layers" src="https://img.shields.io/badge/layers-2-555">
</p>

<p align="center">
  <img src="images/renders/hero_iso_1200.webp" alt="6-channel RTD shield for STM32 Nucleo-64: 3D render of the board, isometric view" width="820">
</p>

<p align="center">
  <img src="images/renders/top_1200.webp" alt="6-channel RTD shield for STM32 Nucleo-64: 3D render of the board, top side" width="400">
  <img src="images/renders/bottom_1200.webp" alt="6-channel RTD shield for STM32 Nucleo-64: 3D render of the board, bottom side" width="400">
</p>

## About

A temperature measurement shield for STM32 Nucleo-64 boards. Two TI ADS124S08 24-bit converters read six PT100 or PT1000 sensors in 2-, 3- or 4-wire connection. The measurement is ratiometric: sensor and reference resistor carry the same current, so the current source's error drops out.

It is made for real cables: every sensor line has ESD protection and survives a wrong connection to 24 V, and the converters detect an open or shorted sensor wire. Each channel has its own fault LED.

## Features

- Two TI ADS124S08 converters on one SPI bus, three channels each
- PT100 and PT1000 in 2-, 3- and 4-wire connection, one jumper per channel
- 0.1 %, 10 ppm/K reference resistor per converter, 100 uA excitation
- Every sensor line protected against ESD and against 24 V
- Low-noise 3.3 V regulator for the analog supply
- Six pluggable 4-pole terminals, six fault LEDs

## Specifications

| | |
|---|---|
| Board | 100.0 x 61.0 mm, 2 copper layers, 1.6 mm |
| Finish | HAL lead-free |
| Parts | 143 |
| Release | rev 1, 2026-12-24 |
| Channels | 6 x PT100 / PT1000 |
| Range | -50 to +250 C |
| Rate | 1 reading per channel and second |
| Host | STM32 Nucleo-64, Arduino headers, SPI mode 1 |
| Supply | 3.3 V and 5 V from the Nucleo, under 5 mA each |
| Assembly | SMD on the top side; terminals through-hole |

## Performance (calculated)

Predictions from the design data, not measurements. No board of this revision has been measured yet. The error budget assumes a one-point calibration of each converter and leaves out the sensor's own tolerance.

| Quantity | Prediction |
|---|---|
| Total error, PT100 and PT1000, 0 to 50 C board temperature | about 0.09 C typical |
| Noise at 20 samples per second | 0.003 C (PT100), 0.002 C (PT1000) |
| Drift of the reference resistor | 0.065 C over 25 K |

## Renders

<p align="center"><img src="images/renders/low_1200.webp" alt="6-channel RTD shield for STM32 Nucleo-64: 3D render of the board, low-angle view" width="600"></p>

## Files

| Folder | Contents |
|---|---|
| [`kicad/`](kicad) | KiCad 10 project: schematic, board, design rules, project libraries |
| [`docs/`](docs) | [schematic.pdf](docs/schematic.pdf), [board_layers.pdf](docs/board_layers.pdf) |
| [`fabrication/`](fabrication) | Gerber and drill files (zip), bill of materials, pick-and-place |
| [`images/`](images) | renders and copper layer pictures |
| [`analysis/`](analysis) | simulation and analysis results: bringup, coupled, dfm, dft, esd, fatigue, hv, ibis, pdn, pdn_step, polarity, retpath, spice, thermal, xtalk |

## Verification

- electrical rules check: 0 errors, 3 warnings
- design rules check: 0 errors, 8 warnings, 0 unconnected, 0 schematic-to-board differences
- Circuit simulations with part tolerances: see analysis/spice
- ESD paths, 24 V on every sensor pin, voltage drop and thermal estimates: see analysis/
- Every result is a prediction from design data; the board has not been measured unless stated.

## How to order

1. Upload `fabrication/gerbers_drill.zip` to your PCB fab; the stackup and finish are in the specifications above.
2. For assembly, use `fabrication/bom_jlcpcb.csv` and `fabrication/cpl_jlcpcb.csv` (JLCPCB format) or the KiCad-format `bom.csv` / `pos.csv`.
3. Check part stock and the footprints against the current data sheets before you order.

## Known issues

Found by the design review of this release; boards built from these files carry them:

- Without calibration the 0.1 % reference resistor alone is worth up to 0.26 C.
- The input current of the converters is typical in the error budget. At the data sheet's maximum it adds up to 0.12 C on a PT100.
- D3 (data ready of the second converter) is also the SWO trace pin of the Nucleo: switch SWO off.
- Set the two chip-select pins to the lowest output speed.
- The release text on the back runs over the board edge: its end, with the revision number, will not be printed.
- The warnings of the two rule checks say only that the project library was not registered on the checking computer.
- Two of the protection diodes sit 5 and 11 mm from their terminal.
- Only one of the Nucleo's mounting holes is used; two more holes sit in the overhangs.

## Notes

- Firmware is not part of this repository.
- STM32 Nucleo is a product name of STMicroelectronics. This board is not made or endorsed by them.
- The renders show the ZeroErrata house look (black solder mask); the released fabrication package names the fab's standard green. Choose the mask colour when you order.
- The 3D models of some parts come from their distributor and are not included; the board opens without them.

## Licence

Released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0): use, modify, make and sell it, also commercially. Provided as is, without warranty.

---

<p align="center">
  Designed by <a href="https://zeroerrata.eu"><b>ZeroErrata</b></a>: PCB design, verified before it is ordered.<br>
  <a href="https://zeroerrata.eu">zeroerrata.eu</a> · <a href="mailto:hello@zeroerrata.eu">hello@zeroerrata.eu</a>
</p>
