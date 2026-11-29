# Foucault 1

A 2-axis stepper driver board for the Foucault camera and telescope gimbal. One USB-C cable powers the board and both motors; an STM32H5 runs the motion control and an on-board Wi-Fi 6 / BLE module handles wireless control.

This is rev 1. It was my first board with more than two layers, designed in Altium and built in about two months (Summer 2026).

<p align="center">
  <img src="docs/gimbal.gif" alt="The gimbal moving a camera on a tripod" height="360">
  &nbsp;
  <img src="docs/board.jpg" alt="The assembled Foucault 1 board" height="360">
</p>

**More photos and the build story:** [gabrielohnstad.com/projects/foucault](https://www.gabrielohnstad.com/projects/foucault.html)

## At a glance

| | |
|---|---|
| Board | 55 × 40.5 mm, 4 layers (Top / GND / Power / Bottom) |
| Parts | 119 placed, ~48 in 0402 |
| MCU | STM32H562RGV6 (Cortex-M33) |
| Power input | USB-C, STUSB4500 PD sink, 5–20 V |
| Logic rail | TPS54202 synchronous buck to 3.3 V |
| Motor drivers | 2× TMC2209, up to 2 A per motor, JST-XH 4-pin outputs |
| Wireless | ST67W611M1, Wi-Fi 6 + Bluetooth LE 5.4 |
| Protection | TVS on VBUS, CC lines and the motor rail |
| Debug | SWD on Mill-Max pogo-pin pads (SWDIO, SWCLK, SWO, NRST, 3.3 V, GND) |
| Firmware | Motion firmware by Gage; bring-up firmware in Rust (`no_std`, [Embassy](https://embassy.dev)) |

## Block diagram

```mermaid
flowchart LR
    USB[USB-C] --> PD[STUSB4500<br>PD sink]
    PD -->|P-FET switch| VM[Motor rail<br>5-20 V]
    VM --> BUCK[TPS54202<br>buck]
    BUCK --> V33[3.3 V]
    VM --> D1[TMC2209<br>axis 1]
    VM --> D2[TMC2209<br>axis 2]
    V33 --> MCU[STM32H562]
    MCU -->|STEP / DIR / EN| D1
    MCU -->|STEP / DIR / EN| D2
    MCU <-->|single-wire UART| D1
    MCU <-->|single-wire UART| D2
    MCU <-->|I2C| PD
    MCU <-->|SPI + UART| WIFI[ST67W611M1<br>Wi-Fi 6 / BLE]
    D1 --> M1((Pan motor))
    D2 --> M2((Tilt motor))
```

## How it works

**Power.** The STUSB4500 negotiates USB Power Delivery with the charger and closes a P-FET switch onto the motor rail once a contract is in place. The TMC2209s run straight off that rail. A TPS54202 buck makes 3.3 V for the MCU and the radio. The MCU can read and reconfigure the PD controller over I2C.

**Motion.** Two TMC2209 drivers take STEP/DIR/EN from the MCU and share one single-wire UART bus, addressed with their MS1/MS2 pins, so the firmware can set current and microstepping at runtime. INDEX and DIAG from each driver come back to the MCU. The system runs open loop: there are no encoders on rev 1.

**Control.** The STM32H562 talks to the ST67W611M1 module over SPI and UART for Wi-Fi and BLE. USB full-speed data from the connector also goes to the MCU.

**Debug.** There's no debug header. SWD and a few test points land on Mill-Max pogo-pin pads, which saves board area and lets a spring-pin fixture clip on for flashing.

## Photos

| X-ray of the assembled board | Altium 3D render |
|---|---|
| ![X-ray](docs/xray.jpg) | ![Render, top](docs/render-top.jpg) |

![Render on the mounting plate](docs/render-mount.jpg)

## Repository layout

| Path | What it is |
|---|---|
| `Gymbal.PrjPcb` | Altium project |
| `PowerRails.SchDoc` | TPS54202 buck and the power rails |
| `MCU.chDoc.SchDoc` | STM32H562 and the ST67W611M1 wireless module |
| `Motordrivers.SchDoc` | The two TMC2209 stages |
| `Digital_IO.SchDoc` | USB-C connector, STUSB4500 PD sink, ESD protection, SWD pogo pads |
| `PCB1.PcbDoc` | Board layout |
| `Gymbal.BomDoc`, `Gymbal.IntLib`, `PCB11.PcbLib` | BOM and libraries |
| [`Project Outputs for Gymbal/Job1.PDF`](Project%20Outputs%20for%20Gymbal/Job1.PDF) | Schematic PDF, readable without Altium |
| `Project Outputs for Gymbal/Gerber`, `NC Drill`, `Pick Place`, `BOM` | Fabrication and assembly outputs |

## Bring-up notes

- A BOM mismatch meant the USB-C receptacle (Amphenol 217179-0003, 16 pins at 0.5 mm pitch) wasn't placed by the assembler. I hand-soldered it. The board booted on the first power-up and drove the gimbal.
- My bring-up firmware is a Rust/Embassy blinky with `defmt` logging over SWD, which confirmed the debug path and clocks. Gage wrote the motion firmware that drives the gimbal.

## Rev 2

Rev 2 is in design. The plan: a slip ring for continuous pan, a DC barrel input alongside USB-C, a hall sensor to home the pan axis, and a separate compute board for camera tracking.

## Author

Gabriel Ohnstad · [gabrielohnstad.com](https://www.gabrielohnstad.com) · [LinkedIn](https://www.linkedin.com/in/gabrielohnstad)
