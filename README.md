# Project Neelam — 4-layer ESP32 + nRF24L01 Wireless IoT Gateway

> *Neelam (नीलम, sapphire): clarity, strength, stability.* A compact gateway that bridges **Wi-Fi/BLE** (ESP32) and **long-range 2.4 GHz RF** (nRF24L01+), built on a 4-layer board with dedicated ground and power planes for clean signal integrity and low EMI.

![Project Neelam – 3D render](docs/images/neelam_3d_top.png)

| MCU | Radios | Board | Size | Inputs | Design |
|---|---|---|---|---|---|
| ESP32-WROOM-32U (u.FL antenna) | Wi-Fi + BLE, nRF24L01+ socket | **4-layer**, 1.6 mm, 1 oz | 67 × 47 mm | 12 V DC jack / solar, USB-C | KiCad 9, Pawan Chandra Pathak |

**Quick links:**
[Schematic PDF](docs/Neelam_schematic.pdf) ·
[BOM](docs/Neelam_BOM.csv) ·
[Gerbers + drill](hardware/fab/Neelam_gerbers.zip) ·
[KiCad project](hardware/) ·
[**Interactive 3D model**](hardware/3d/Neelam.stl) ·
[DRC report](docs/Neelam_DRC.rpt)

---

## Contents
1. [What it is](#1-what-it-is)
2. [Block diagram](#2-block-diagram)
3. [Power architecture](#3-power-architecture)
4. [Interfaces and pin map](#4-interfaces-and-pin-map)
5. [PCB stack-up and layout](#5-pcb-stack-up-and-layout)
6. [3D model](#6-3d-model)
7. [Bring-up checklist](#7-bring-up-checklist)
8. [Known issues and next revision](#8-known-issues-and-next-revision)
9. [Repository layout](#9-repository-layout)

---

## 1. What it is

A general-purpose wireless node/gateway:
- **ESP32** handles Wi-Fi / BLE, cloud or phone connectivity, and the application logic.
- **nRF24L01+** (plug-in module, PA/LNA versions supported) gives a low-power, long-range link to field sensor nodes that do not need Wi-Fi.
- Runs from a **12 V adapter, a solar/battery 12 V rail, or USB-C**, so the same board works on the bench and in the field.

**Applications:** smart agriculture (remote sensor collection), industrial IoT in electrically noisy environments, a smart-home hub for custom nodes, and wireless monitoring and automation.

---

## 2. Block diagram

```mermaid
flowchart LR
  DC[12 V DC jack / Solar+] --> RP[IRF9383M P-FET<br/>reverse-polarity]
  RP --> BUCK[TPS563200 buck<br/>12 V → 5 V, 3 A]
  USB[USB-C 5 V<br/>CC 5.1 k] --> OR[Schottky OR-ing]
  BUCK --> OR
  OR --> LDO[NCP1117-3.3 LDO]
  LDO --> ESP[ESP32-WROOM-32U]
  ESP -- SPI --> NRF[nRF24L01+ socket]
  ESP -- I2C --> GROVE[I2C / OLED connector]
  ESP -- UART0 --> PROG[CP2102 programming header]
  BTN[BOOT / EN buttons] --> ESP
```

---

## 3. Power architecture

| Stage | Part | Notes |
|---|---|---|
| Input 1 | 12 V barrel jack (J2), also used for a solar/battery 12 V rail | Primary field supply |
| Reverse polarity | **IRF9383M** P-channel MOSFET (DirectFET), 10 V zener gate clamp (D1) + 100 k | Near-zero drop compared with a series diode; protects against a reversed adapter or battery |
| Main regulator | **TPS563200** 3 A synchronous buck, 3.3 µH SWPA5040 inductor, 2 × 10 µF/25 V input, 3 × 22 µF output | 12 V → 5 V at high efficiency; input caps placed directly at VIN/GND to keep the hot loop small |
| Input 2 | USB-C (J3), 5.1 k CC pull-downs | Bench power (power-only; programming is through the CP2102 header) |
| OR-ing | Schottky (D5) and jumper JP2 | Prevents USB and buck outputs back-feeding each other |
| Logic rail | **NCP1117-3.3** LDO, 10 µF in / out + tantalum bulk | Low-noise 3.3 V for the ESP32 and the nRF24 (RF modules are sensitive to switching ripple) |
| Indication | Status LEDs on the power rails (1 red, 2 green) | Instant visual rail check |
| Test points | TP1–TP5 on input, buck output, 5 V and 3.3 V | Probe without touching component pads |

**Why buck + LDO:** the buck handles the large 12 V → 5 V step efficiently (no heat), and the LDO after it gives the RF parts a quiet 3.3 V rail. This trades a little efficiency for much better RF performance, which suits a radio gateway.

---

## 4. Interfaces and pin map

| Function | ESP32 GPIO | Connector |
|---|---|---|
| nRF24 CE | IO17 | J7 pin 3 |
| nRF24 CSN | IO5 | J7 pin 4 |
| nRF24 SCK | IO18 (VSPI) | J7 pin 5 |
| nRF24 MOSI | IO19 | J7 pin 6 |
| nRF24 MISO | IO21 | J7 pin 7 |
| I2C SDA / SCL | IO23 / IO22 | J4 (4-pin: GND, SDA, SCL, 3V3) |
| UART0 TX / RX | IO1 / IO3 | J1 (CP2102 programming header) |
| BOOT | IO0 | SW1 (Flash) |
| RESET | EN | SW2, RC delay (10 k / 100 nF) |

**Spare GPIO for expansion:** IO2, IO4, IO12–IO16, IO25–IO27, IO32, IO33, IO34/35 (input-only).
Strapping pins IO2, IO12 and IO15 are left unconnected so they keep their default boot state; IO0 is used only for the BOOT button.

---

## 5. PCB stack-up and layout

| Layer | Thickness | Use |
|---|---|---|
| F.Cu | 35 µm | Components, signals, local power pours (VBUS, 5 V, 3.3 V, buck output) |
| Prepreg | 0.10 mm | |
| **In1.Cu** | 35 µm | **Solid ground plane**: reference for every top-layer signal |
| Core | 1.24 mm | |
| **In2.Cu** | 35 µm | **Power plane** |
| Prepreg | 0.10 mm | |
| B.Cu | 35 µm | Ground pour, cross-unders |

**Why 4 layers on a small board:** with the ground plane only 0.1 mm under the top layer, every signal has a short, unbroken return path. That cuts loop area, which reduces both EMI and susceptibility to noise, and keeps the switching regulator's noise away from the 2.4 GHz radios.

**Layout decisions**
- **Floor-plan by function:** power entry (DC jack, USB-C, reverse-polarity FET, buck) on the left edge; ESP32 and the nRF24 socket on the right. Noisy and sensitive sections are physically separated.
- **Buck hot loop:** VIN caps, TPS563200 and inductor kept tight on one layer, with the feedback divider away from the switch node.
- **RF:** ESP32-WROOM-32U uses an external antenna (u.FL), so the module can sit inside a metal enclosure; the nRF24 socket is at the board edge so its antenna overhangs clear of copper.
- **SPI routing:** the nRF24 bus is routed as a short grouped bundle over the unbroken In1 ground.
- **Thermal and return paths:** copper pours on power nets, GND stitching vias around the board and next to every decoupling capacitor.
- **Serviceability:** test points on every rail, rail LEDs, and socketed radio and programmer, so a faulty module is swapped rather than reworked.

<p>
  <img src="docs/images/neelam_top_flat.png" width="49%" alt="Top view">
  <img src="docs/images/neelam_bottom.png" width="49%" alt="Bottom view">
</p>

| F.Cu | In1.Cu (GND) | In2.Cu (power) | B.Cu |
|---|---|---|---|
| ![](docs/images/neelam_F_Cu.svg) | ![](docs/images/neelam_In1_Cu.svg) | ![](docs/images/neelam_In2_Cu.svg) | ![](docs/images/neelam_B_Cu.svg) |

---

## 6. 3D model

| File | Use |
|---|---|
| [`Neelam.stl`](hardware/3d/Neelam.stl) | **Open on GitHub to rotate, zoom and pan the populated board in the browser** |
| [`Neelam.glb`](hardware/3d/Neelam.glb) | Full-colour model (Windows 3D Viewer, Blender, or [gltf-viewer.donmccurdy.com](https://gltf-viewer.donmccurdy.com)) |
| [`Neelam.step`](hardware/3d/Neelam.step) | Mechanical CAD for enclosure design |

---

## 7. Bring-up checklist

1. **Before power:** check 12 V-to-GND, 5 V-to-GND and 3.3 V-to-GND for shorts (> 1 kΩ expected).
2. **Current-limited 12 V (100 mA limit):** input LED on; reverse the supply once and confirm no current flows (reverse-polarity test).
3. **Buck:** 5 V on the buck-output test point within ±2 %; check switch-node ripple with a scope.
4. **LDO:** 3.3 V at TP5; rail LED on.
5. **USB-C only:** board powers from USB; confirm no back-feed into the 12 V side.
6. **Programming:** CP2102 on J1, hold BOOT, tap EN, flash a blink/serial sketch.
7. **Radio:** nRF24 `printDetails()` shows the correct register dump; run a ping-pong test against a second node.
8. **Wi-Fi:** connect to an AP with the external antenna fitted and log RSSI.

---

## 8. Known issues and next revision

Taken from the KiCad DRC and schematic-parity report ([Neelam_DRC.rpt](docs/Neelam_DRC.rpt)). 0 unconnected nets.

| Item | Detail | Plan |
|---|---|---|
| Keep-out violations | Short GND stitching tracks run through a footprint keep-out area (199 items) | Re-route or adjust the keep-out before fab |
| USB-C drill | Receptacle mechanical holes at 0.19 mm, below the 0.30 mm board rule | Use the vendor-recommended footprint variant |
| Schematic ↔ PCB parity | Connectors J4/J7 named `LED` / `NRFMODULE` on the PCB | Run *Update PCB from Schematic* |
| Library sync | 33 footprints differ from the current library version | Refresh footprints from the library |
| Auto-programming | Flash needs BOOT/EN buttons | Rev B: on-board CP2102N with DTR/RTS auto-reset, ESD array on USB-C |

---

## 9. Repository layout

```
hardware/
  Neelam.kicad_pro / .kicad_sch / .kicad_pcb    KiCad project
  fab/Neelam_gerbers.zip                         Gerbers + Excellon drill
  3d/Neelam.(stl|glb|step)                       3D models
docs/
  Neelam_schematic.pdf, Neelam_BOM.csv, Neelam_DRC.rpt
  images/                                        Renders and per-layer copper plots
```

---

**Designed by Pawan Chandra Pathak** — Embedded Hardware Engineer · KiCad · ESP32 · RF
*All rights reserved. Shared for portfolio viewing only; not licensed for reuse or manufacture.*
