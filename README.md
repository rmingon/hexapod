<h1 align="center">Hexapod</h1>

<p align="center">
  Open hardware walking robot built around MG996R servos: a custom servo control board,<br>
  ESP32 firmware with Wi-Fi and LIDAR, and a 3D printable four leg frame.
</p>

<p align="center">
  <a href="https://makerworld.com/en/models/3794226-open-hardware-quadruped-robot-for-12-mg996r-servos"><img src="https://img.shields.io/badge/Download_on-MakerWorld-00AE42?style=for-the-badge&logo=bambulab&logoColor=white" alt="Download on MakerWorld"></a>
</p>

<p align="center">
  <img src="docs/images/quadruped_walk.gif" alt="Four leg frame walking a trot gait in CAD" width="760">
</p>

## Contents

- [Overview](#overview)
- [Project status](#project-status)
- [Repository layout](#repository-layout)
- [Mechanics](#mechanics)
- [Electronics](#electronics)
- [Firmware](#firmware)
- [Roadmap](#roadmap)
- [License](#license)

## Overview

| | |
|---|---|
| Actuators | TowerPro MG996R, three per leg |
| Frame | Four legs (12 servos). An earlier six leg frame (18 servos) is retired |
| Controller board | `servo_control`: ESP32-WROOM-32 and ATmega2560 on one I2C bus, 18 servo outputs |
| Power | Two 18650 cells in series with on-board charger, or 9 V DC jack |
| Sensors | YDLIDAR X4 over UART, GY-87 IMU header on I2C |
| Remote link | Wi-Fi, UDP |

## Project status

| Part | Status |
|---|---|
| Six leg frame | Retired. It was assembled with the board and 18 servos; its printable parts are no longer in the repository |
| Four leg frame | Printed and assembled with the board and 12 servos, see the [photos](#four-leg-frame) |
| `servo_control` board | Schematic and layout done in KiCad 7. The power stage has open review points, see [Electronics](#electronics) |
| ESP32 firmware | Wi-Fi, UDP listener and LIDAR control are in place. The servo driver still targets the earlier PCA9685 board |
| ATmega2560 firmware | Placeholder |

## Repository layout

```
code/                  ESP32 firmware (PlatformIO, Arduino framework)
servo_control/code/    ATmega2560 firmware (AVR, Eclipse project)
pcb/servo_control/     KiCad project of the controller board
pcb/lib/               ESP32-WROOM-32 symbol, footprint and 3D model
stl/quadruped/         Printable parts of the four leg frame, with build notes
datasheet/             MG996R datasheet
docs/images/           Renders, animations and photos used in this page
```

## Mechanics

### Four leg frame

A compact frame for 12 servos. Each leg has three joints (coxa, femur, tibia) and the top plate carries the `servo_control` board above its two 18650 holders.

<p align="center">
  <img src="docs/images/quadruped_iso.png" alt="Four leg frame, isometric view" width="49%">
  <img src="docs/images/quadruped_turntable.gif" alt="Four leg frame, turntable view" width="49%">
</p>
<p align="center">
  <img src="docs/images/quadruped_top.png" alt="Four leg frame, top view" width="38%">
  <img src="docs/images/quadruped_side.png" alt="Four leg frame, side view" width="60%">
</p>

| | |
|---|---|
| Body plates | 164 x 124 mm, 30 mm apart |
| Stance at rest | 321 x 236 mm between foot tips |
| Ground clearance | 38 mm under the bottom plate |
| Leg segments | Coxa 44 mm, femur 60 mm, tibia 100 mm |
| Coxa pivot | Servo horn on top, 623ZZ bearing underneath |
| Printed parts | 14 parts from 6 files, about 380 cm3 of solid volume |
| Wiring | Cable tie slots on both plates, the femurs, the tibias and the coxa supports |

| Joint | Travel from the rest pose |
|---|---|
| Coxa | 45 degrees each way |
| Femur | 60 degrees up, 30 degrees down |
| Tibia | 90 degrees outward, 20 degrees inward |

The animation at the top of this page is a trot gait driven through the joints of the CAD assembly: 50 mm stride, 28 mm foot lift, feet moving on straight lines. No part interferes at any of the checked poses of the cycle.

The frame printed and assembled, with the `servo_control` board on the top plate and its 12 MG996R servos:

<p align="center">
  <img src="docs/images/build_iso.jpg" alt="Assembled four leg frame, front three quarter view" width="760">
</p>
<p align="center">
  <img src="docs/images/build_top.jpg" alt="Assembled four leg frame seen from above, with the servo_control board" width="37%">
  <img src="docs/images/build_leg.jpg" alt="Close-up of a femur and tibia with their servos" width="62%">
</p>

Files, quantities, hardware list and assembly notes are in [stl/quadruped](stl/quadruped/README.md). The printable parts are also on [MakerWorld](https://makerworld.com/en/models/3794226-open-hardware-quadruped-robot-for-12-mg996r-servos).

### Six leg frame

The original frame for 18 servos, now replaced by the four leg frame. Its printable parts were removed from the repository and remain in the git history, up to commit `8756e27`.

<p align="center">
  <img src="on_her_legs.jpg" alt="Six leg frame with the board fitted" width="420">
</p>

## Electronics

The `servo_control` board gathers the whole robot on one 94.6 x 66.7 mm two layer PCB.

- ESP32-WROOM-32 for Wi-Fi, LIDAR and high level control
- ATmega2560 generating the 18 servo signals, linked to the ESP32 over I2C
- 18 three pin servo headers (ground, power, signal) along the two long edges
- Rails: 3.3 V for the ESP32, 5 V for the ATmega2560 and the LIDAR, 6 V for the servos
- Two 18650 holders in series with an MCP73213 charger, plus a 9 V DC jack
- Connectors for a YDLIDAR X4, a GY-87 IMU, an FTDI adapter (ESP32) and an AVR ISP programmer (ATmega2560)

| Schematic | Layout |
|---|---|
| ![Schematic](schema_view.png) | ![Layout](pcb_view.png) |

<p align="center">
  <img src="3d_view.png" alt="3D view of the servo_control board" width="640">
</p>

Before ordering boards from the current revision:

- The power stage has open review points: the feedback divider of the 6 V servo regulator, the part numbers of the 3.3 V and 5 V regulators, the current rating of the battery path and the side on which the battery holders are placed.
- The fabrication files in `pcb/servo_control/plot` were generated from an earlier, smaller outline. Regenerate them from the KiCad project.
- The board has no mounting holes. The four leg frame holds it with printed supports and a cable tie.

## Firmware

### ESP32

PlatformIO project in `code/`, target `esp32dev`, Arduino framework.

1. Create `code/src/Conf.h` with the Wi-Fi credentials. This file is ignored by git.

   ```c
   #define SSID "your-network"
   #define PASS "your-password"
   ```

2. Build, flash and open the serial monitor (115200 baud).

   ```sh
   cd code
   pio run --target upload
   pio device monitor
   ```

What it does today:

- Joins the Wi-Fi network and listens for UDP packets on port 1234
- Starts the YDLIDAR X4 and reads it on UART2 at 128000 baud (RX 16, TX 17)
- Drives two PCA9685 controllers at I2C addresses 0x40 and 0x41, as on the earlier board revision

### ATmega2560

`servo_control/code/main.c` is a placeholder for the servo signal generator. Flash it through the 6 pin ISP header of the board.

## Roadmap

- [x] Servo driver based on PCA9685
- [x] ESP32 on the board
- [x] IMU header
- [x] First boards ordered from JLCPCB
- [x] 2S Li-ion charger
- [x] Servo signals moved to an ATmega2560
- [x] Four leg frame for 12 servos (CAD)
- [x] Print and assemble the four leg frame
- [ ] Servo firmware for the ATmega2560 and its I2C protocol with the ESP32
- [ ] Inverse kinematics and gaits
- [ ] Replace the ESP32 with a Kendryte K210

## License

Copyright (c) 2023-2026 Ronan Mingon. Source location: https://github.com/rmingon/hexapod

| Part | License |
|---|---|
| Controller board (`pcb/servo_control/`) | [CERN-OHL-S-2.0](LICENSES/CERN-OHL-S-2.0.txt) |
| Printable parts (`stl/`), documentation and images | [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt) |
| Firmware (`code/`, `servo_control/code/`) | [MIT](LICENSES/MIT.txt) |

Third-party files keep their own terms: the AsyncUDP library in `code/lib/AsyncUDP` (LGPL 2.1, from arduino-esp32), the ESP32-WROOM-32 library parts in `pcb/lib` and the MG996R datasheet. See [LICENSE](LICENSE) for the details.
