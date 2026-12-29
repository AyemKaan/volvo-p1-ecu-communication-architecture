<!--
  ============================================================================
  Volvo P1 (C30 / S40 / V50 / C70) Multi-ECU Communication Architecture
  Author  : Kaan Yıldırım (Ayem Kaan Yildirim)
  Website : https://kaanyildirim.com/
  Repo    : https://github.com/AyemKaan/volvo-p1-ecu-communication-architecture
  Copyright (C) 2026 Kaan Yıldırım (Ayem Kaan Yildirim) — Licensed under GNU GPL-3.0
  SPDX-License-Identifier: GPL-3.0-or-later
  GPL-3.0 Sec. 7(b): Mandatory attribution — retain Kaan Yıldırım, https://kaanyildirim.com/ & https://github.com/AyemKaan/volvo-p1-ecu-communication-architecture in all copies, UIs & forks.
  ============================================================================
-->

# Volvo P1 (C30 / S40 / V50 / C70) — Multi-ECU Communication Architecture

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Author](https://img.shields.io/badge/Author-Kaan%20Y%C4%B1ld%C4%B1r%C4%B1m-0284c7.svg)](https://kaanyildirim.com/)
[![Platform](https://img.shields.io/badge/Platform-Volvo%20P1%20(C30%2FS40%2FV50%2FC70)-0f172a.svg)](#1-full-vehicle-topology--dual-mcu-cem-architecture)
[![MCUs](https://img.shields.io/badge/MCUs-MC9S12XDT256%20%7C%20MC9S12HZ256%20%7C%20MPC562-15803d.svg)](#verified-mscan-clock--scilin-controller-configuration)

**English (this document)** · **[Türkçe Tam Doküman (`docs/CEM_CEML_DIM_HABERLESME_MIMARISI_TR.md`)](docs/CEM_CEML_DIM_HABERLESME_MIMARISI_TR.md)**

Architectural reference describing how the **Volvo P1 platform (`C30 / S40 / V50 / C70`)** electronic control units communicate in factory configuration — focusing on the Delphi **`PJB_A` (`31254749`)** dual-MCU **CEM (`0x50`) / CEML (`0x40`)** central gateway, **DIM (`0x51`, `31296236`)** instrument cluster, **BCM (`0x01`)** ABS/DSTC controller, **ECM (`0x11`, Bosch `EDC16C34` / `MPC562`)** engine controller, **LIN** sub-networks, and the **`ICM / IAM / AUD` `MOST` fiber-optic infotainment ring**.

> [!NOTE]
> **Architecture Documentation Only:** This repository explains the **OEM working architecture** of the vehicle network. No firmware dumps, personal vehicle identifiers, or custom modification guides are included.

---

## Table of Contents

1. [Full Vehicle Topology & Dual-MCU CEM Architecture](#1-full-vehicle-topology--dual-mcu-cem-architecture)
2. [PCB-Internal `CEM 0x50 ↔ CEML 0x40` Inter-MCU CAN Bus (`250 kbps`)](#2-pcb-internal-cem-0x50--ceml-0x40-inter-mcu-can-bus-250-kbps)
3. [Volcano Communication Engine, LIN Buses & End-to-End Signal Flows](#3-volcano-communication-engine-lin-buses--end-to-end-signal-flows)
4. [Bidirectional `BCM 0x01 ↔ CEM 0x50` and `DIM 0x51 ↔ CEM 0x50 ↔ ECM 0x11` Flow](#4-bidirectional-bcm-0x01--cem-0x50-and-dim-0x51--cem-0x50--ecm-0x11-flow)
5. [`CEM` / `CEML` → `DIM 0x51` (`125 kbps MS-CAN`) & Instrument Cluster Architecture](#5-cem--ceml--dim-0x51-125-kbps-ms-can--instrument-cluster-architecture)
6. [Lighting & Body Output Electrical Architecture + Physical Wiring Limits](#6-lighting--body-output-electrical-architecture--physical-wiring-limits)
7. [Infotainment Network (`ICM 0x54` · `IAM 0x72` · `AUD 0x6D` · `MOST`) & Broadcasts](#7-infotainment-network-icm-0x54--iam-0x72--aud-0x6d--most--broadcasts)
8. [Related Open-Source Projects](#8-related-open-source-projects)
9. [License & Mandatory Attribution (`GNU GPL-3.0 Section 7(b)`)](#9-license--mandatory-attribution-gnu-gpl-30-section-7b)

---

## 1. Full Vehicle Topology & Dual-MCU CEM Architecture

On the Volvo P1 platform, the **CEM (`Central Electronic Module`)** consists of **two separate `MC9S12XDT256` microcontrollers** mounted on a single Delphi **`PJB_A` (`31254749`)** PCB, linked by a dedicated **`250 kbps` internal CAN bus** that never reaches the OBD-II connector. Together, both MCUs coordinate **all 6 vehicle communication layers**:

- **`CEM 0x50` (Main / HS-CAN & Front Body):** `8 MHz` crystal (`SYNR=4, REFDV=0` → **`40 MHz` BUSCLK**), 3 active CAN controllers (`HS 500k`, `MS 125k`, `Inter-MCU 250k`) + 2 × **`9,615 bps` LIN** (`SCI1` / `SCI0`). Manages powertrain gateway routing, vehicle configuration storage (`CarConfig`), immobilizer/security handshake, front exterior lighting MOSFET/PWM outputs, and ignition-ON functions.
- **`CEML 0x40` (Sub / LS-CAN & 24/7 Sleep Supervisor):** `4 MHz` crystal (`SYNR=8, REFDV=0` → **`36 MHz` BUSCLK**; ignition-OFF `PLLSEL=0` → **`2 MHz` low-power BUSCLK**), 2 active CAN controllers (`MS 125k`, `Inter-MCU 250k`) + 1 × **`9,615 bps` LIN** (`SCI1`) + 1 × **`11,364 bps` RF/serial link** (`SCI0`). Monitors remote key-fob RF at low standby current while asleep, drives the **`SCL` steering column lock**, alarm siren, rear brake lamps, and interior ambient lighting.
- **Parallel `MS-CAN` Connection:** Both `CEM 0x50` (`MSCAN0`) and `CEML 0x40` (`MSCAN0`) sit in parallel on the **`125 kbps` MS-CAN** bus (OBD Pins 3/11), allowing either MCU to exchange messages directly with `DIM`, `DDM/PDM`, `CCM`, `SRS`, `PAM`, and `ICM`.

```mermaid
flowchart TB
    OBD["OBD-II Connector<br/>Pins 6/14: HS-CAN 500k | Pins 3/11: MS-CAN 125k<br/>OBD-II (0x7DF/0x7E0) + D2-on-CAN (0x000FFFFE)"]

    subgraph HS["1. HS-CAN — 500 kbps (Powertrain / Chassis / Safety)"]
        ECM["ECM 0x11/0x7A (EDC16C34)<br/>Dual TouCAN_A + TouCAN_B"]
        BCM["BCM 0x01 (ABS/DSTC)<br/>Wheel Speed & Validity"]
        EPS["EPS 0x30 (Steering)"]
        SWM["SWM 0x49/0x48 (Stalks & Wheel)"]
        ADM["ADM 0x0B (Eolys Additive)"]
        HS_OPT["Optional: TCM 0x6E / SAS 0x02 / DEM 0x1A"]
    end

    subgraph PJB["Delphi PJB_A (31254749) — Dual MC9S12XDT256 Central Gateway"]
        CEM["CEM 0x50 (40 MHz PLL)<br/>MSCAN4: HS 500k | MSCAN0: MS 125k<br/>MSCAN1: Inter-MCU 250k<br/>SCI1/SCI0: LIN 1 & LIN 2 (9615 bps)<br/>113 Auto Gateway Routes"]
        CEML["CEML 0x40 (36 MHz / 2 MHz Sleep)<br/>MSCAN2: Inter-MCU 250k | MSCAN0: MS 125k<br/>SCI1: LIN 3 (9615 bps)<br/>SCI0: RF Serial (11364 bps)<br/>3 Auto Gateway Routes"]
        CEM <-->|"2. PCB-Internal Inter-MCU CAN<br/>250 kbps (4 x 8B Shared Bridge)<br/>NOT routed to OBD-II"| CEML
    end

    subgraph MS["3. MS-CAN — 125 kbps (Body / Comfort / Cluster)"]
        DIM["DIM 0x51 (31296236)<br/>MC9S12HZ256 | 4 TX / 33 RX"]
        CCM["CCM 0x29 (Climate)"]
        DDM["DDM 0x43 / PDM 0x45<br/>(Doors & Mirror Lamps)"]
        SRS["SRS 0x58 (Airbag)"]
        PAM["PAM 0x63 (Park Assist)"]
        ICM["ICM 0x54 (Display / MOST Gateway)"]
        MS_OPT["Optional: KVM 0x57 / PSM 0x2E"]
    end

    subgraph LIN["4. 4x Serial / LIN Buses (Masters: CEM & CEML)"]
        LIN1["CEM LIN 1 (SCI1, 9615 bps, 13 frames)<br/>WMM (Wiper) · RSM (Rain/Light) · ACM (Alt.)"]
        LIN2["CEM LIN 2 (SCI0, 9615 bps, 8 frames)<br/>Auxiliary Front/Cabin Sub-Modules"]
        LIN3["CEML LIN 3 (SCI1, 9615 bps, 15 frames)<br/>SCL (Steering Lock) · SCM (Siren) · MMS"]
        SER4["CEML Serial 4 (SCI0, 11364 bps)<br/>RF Remote Receiver (RFR)"]
    end

    subgraph MOST["5. MOST Fiber-Optic Ring (~22.5 Mbps)"]
        IAM["IAM 0x72 (Audio / CD / USB)"]
        AUD["AUD 0x6D (External Amplifier)"]
        MOST_OPT["Optional: SUB / PHM / MMM"]
    end

    HW["6. Direct Hardware Layer<br/>MOSFET / PWM / Shunt Current ADC<br/>(Headlamps, Signals, Brakes, Interior)"]

    OBD <--> HS
    OBD <--> MS
    HS <--> CEM
    CEM <--> MS
    CEML <--> MS
    CEM <--> LIN1
    CEM <--> LIN2
    CEML <--> LIN3
    CEML <--> SER4
    ICM <-->|"MS-CAN ↔ MOST Bridge"| IAM
    IAM <--> AUD
    AUD <--> MOST_OPT
    CEM --> HW
    CEML --> HW
```

### Verified MSCAN, Clock & SCI/LIN Controller Configuration

| Module | Clock / PLL | Controller | Timing (`BTR` / `SBR`) | Bitrate | Bus |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CEM `0x50`** | `8 MHz` → **`40 MHz`** (`SYNR=4, REFDV=0`) | `MSCAN4` | `BTR0=0x40, BTR1=0x2B` | **500 kbps** | HS-CAN (OBD 6/14) |
| **CEM `0x50`** | `8 MHz` → **`40 MHz`** | `MSCAN0` | `BTR0=0xC3, BTR1=0x49` | **125 kbps** | MS-CAN (OBD 3/11) |
| **CEM `0x50`** | `8 MHz` → **`40 MHz`** | `MSCAN1` | `BTR0=0x41, BTR1=0x49` | **250 kbps** | Internal Inter-MCU (`↔ CEML`) |
| **CEM `0x50`** | `40 MHz` BUSCLK | `SCI1` (`LIN 1`) | `SBR=260`, Break `391` | **9,615 bps** | `13` frames (`WMM`/`RSM`/`ACM`) |
| **CEM `0x50`** | `40 MHz` BUSCLK | `SCI0` (`LIN 2`) | `SBR=260`, Break `391` | **9,615 bps** | `8` frames (aux LIN) |
| **CEML `0x40`** | `4 MHz` → **`36 MHz`** (`SYNR=8`) / **`2 MHz` sleep** | `MSCAN0` | `BTR0=0xC1, BTR1=0x49` | **125 kbps** | MS-CAN (OBD 3/11, parallel) |
| **CEML `0x40`** | `4 MHz` → **`36 MHz` / `2 MHz`** | `MSCAN2` | `BTR0=0x40, BTR1=0x49` | **250 kbps** | Internal Inter-MCU (`↔ CEM`) |
| **CEML `0x40`** | `36 MHz` / `2 MHz` BUSCLK | `SCI1` (`LIN 3`) | `SBR=234`/`13`, Break `352`/`20` | **9,615 bps** | `15` frames (`SCL`/`SCM`/`MMS`) |
| **CEML `0x40`** | `36 MHz` / `2 MHz` BUSCLK | `SCI0` (`Serial 4`) | `SBR=198`/`11` | **11,364 bps** | RF Remote (`RFR`) / serial |
| **DIM `0x51`** | `16 MHz` (`8 MHz` MSCAN) | `MSCAN0` | `BTR0=0xC3, BTR1=0x49` | **125 kbps** | MS-CAN (`4` TX / `33` RX) |

> **Sleep-mode baudrate stabilization on `CEML 0x40`:** When the vehicle is locked with ignition OFF, `CEML` disables its PLL and drops from `36 MHz` to **`2 MHz`** to minimize standby drain. Built-in divider lookup tables switch `SCI0/SCI1` dividers automatically (`234→13` and `198→11`) so `9,615 bps` and `11,364 bps` stay locked across sleep and wake states.

### Diagnostic & Protocol Layers

| Layer | CAN ID / Addressing | Scope |
| :--- | :--- | :--- |
| **Standard `OBD-II`** | `11-bit` `0x7DF` / `0x7E0 ↔ 0x7E8` (HS-CAN) | `ECM` emissions, live PIDs (`0x01`), Mode `03`/`04` DTCs only |
| **Volvo `D2-on-CAN`** | `29-bit` `0x000FFFFE` functional request (HS + MS) | All control units: identification (`0xB9`), DTC read/clear (`0xAE`/`0xAF`), and configuration read (`0xB9 0xFC`). `ICM (0x54)` bridges `MOST` modules `IAM (0x72)` and `AUD (0x6D)` to `MS-CAN`. |

---

## 2. PCB-Internal `CEM 0x50 ↔ CEML 0x40` Inter-MCU CAN Bus (`250 kbps`)

The two `MC9S12XDT256` processors inside the `PJB_A` housing synchronize state like a shared **32-byte mailbox bridge** over **four 8-byte CAN frames** at `250 kbps`. Because this bus stays entirely on the internal PCB traces, it is **never visible on the OBD-II connector**:

| Direction | 29-bit CAN ID | Payload | Functional Domain |
| :--- | :--- | :--- | :--- |
| **CEM → CEML** | `0x00000004` | `8 bytes` | Ignition/powertrain status, exterior lighting state, engine speed (`RPM`) |
| **CEM → CEML** | `0x00200004` | `8 bytes` | Multiplexed vehicle configuration (`CarConfig`), filtered vehicle speed |
| **CEML → CEM** | `0x00100002` | `8 bytes` | Interior state, lock/alarm feedback, steering column lock (`SCL`) & lighting status |
| **CEML → CEM** | `0x00300002` | `8 bytes` | Sleep/wake coordination, remote key-fob events, and auxiliary body status |

---

## 3. Volcano Communication Engine, LIN Buses & End-to-End Signal Flows

Both `CEM` microcontrollers run the **Volcano** real-time communication stack, which cleanly separates raw signal transport from application logic:

- **Automatic Signal Gateway (`116` total routes):** Copies raw telemetry signals (`RPM`, vehicle speed, coolant temperature, steering wheel buttons, climate/body flags) automatically upon frame reception without invoking application decision logic.
- **Application-Level Signal Engine (`SendSignal`):** Used whenever timing, arbitration, safety interlocks, or configuration rules are required (lighting control, immobilizer handshake, `CarConfig` broadcasts, wiper logic). Signals are defined by 11-byte descriptors specifying destination buffer, bit mask, shift, update flag, and periodic vs. event-driven trigger mode.

### Automatic Gateway Route Distribution (`116` Routes)

| MCU | Total Routes | Source → Destination Breakdown |
| :--- | :---: | :--- |
| **`CEM 0x50`** | **`113`** | `HS-CAN → MS-CAN` (**71**) · `MS-CAN → HS-CAN` (**25**) · `Inter-MCU → HS-CAN` (**6**) · `LIN 2 → MS-CAN` (**6**) · `HS-CAN → Inter-MCU` (**4**) · `MS-CAN → Inter-MCU` (**1**) |
| **`CEML 0x40`** | **`3`** | `Inter-MCU → MS-CAN` (**3**) |

### Volcano LIN Master Frame Tables (`36` Total Frames)

| Bus | Bitrate | Direction | LIN IDs (Protected PID) | DLCs | Typical Sub-Modules |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`CEM LIN 1`** (`SCI1`) | `9,615 bps` | **TX (`5`)** | `0x22(E2)`, `0x30(F0)`, `0x31(B1)`, `0x32(32)`, `0x35(F5)` | `4, 8, 8, 8, 8` | `WMM` (Wiper), `RSM` (Rain/Light), `ACM` (Alternator) |
| **`CEM LIN 1`** (`SCI1`) | `9,615 bps` | **RX (`8`)** | `0x01(C1)`, `0x20(20)`, `0x21(61)`, `0x23(A3)`, `0x36(76)`, `0x37(37)`, `0x3C(3C)`, `0x3F(BF)` | `2, 4, 4, 4, 8, 8, 8, 8` | `WMM`, `RSM`, `ACM` status |
| **`CEM LIN 2`** (`SCI0`) | `9,615 bps` | **TX (`2`)** | `0x20(20)`, `0x3C(3C)` | `4, 8` | Auxiliary front/cabin sub-modules |
| **`CEM LIN 2`** (`SCI0`) | `9,615 bps` | **RX (`6`)** | `0x01(C1)`, `0x02(42)`, `0x31(B1)`, `0x33(73)`, `0x34(B4)`, `0x35(F5)` | `2, 2, 8, 8, 8, 8` | Auxiliary sensor status |
| **`CEML LIN 3`** (`SCI1`) | `9,615 bps` | **TX (`5`)** | `0x01(C1)`, `0x04(C4)`, `0x05(85)`, `0x24(64)`, `0x28(A8)` | `2, 2, 2, 8, 8` | `SCL` (Steering Lock), `SCM` (Siren), `MMS` |
| **`CEML LIN 3`** (`SCI1`) | `9,615 bps` | **RX (`10`)** | `0x13(D3)`, `0x15(55)`, `0x25(25)`, `0x30(F0)`, `0x31(B1)`, `0x32(32)`, `0x33(73)`, `0x34(B4)`, `0x35(F5)`, `0x39(39)` | `2, 8, 4, 8, 8, 8, 8, 8, 8, 8` | `SCL`, `SCM`, `MMS` status |

### 5 End-to-End Real Vehicle Signal Flows

1. **Ignition, `SCL` Unlock & Immobilizer Start Authorization:** Key transponder / RF remote (`11,364 bps` `CEML SCI0`) → `CEML LIN 3` (`9,615 bps`) unlocks **`SCL`** → `250 kbps Inter-MCU` (`0x00100002` / `0x00300002`) → `CEM 0x50` validates immobilizer challenge → `500 kbps HS-CAN` (`0x1A200020` / `0x1BA0493C` / `0x1BE0493C`) authorizes fuel/crank on `ECM 0x11`.
2. **Steering Column Stalk (`SWM`) → Turn Signals / Flash-to-Pass / Hazards:** `SWM 0x49` → `500k HS-CAN` → `CEM 0x50` flasher state machine → front/rear turn MOSFETs + `250k Inter-MCU` → `CEML` + `125k MS-CAN` → `DIM 0x51` arrows/audible click and `DDM/PDM` mirror repeaters.
3. **Engine RPM, Vehicle Speed & Coolant Telemetry:** `ECM 0x11` + `BCM 0x01` (with speed validity flag) → `500k HS-CAN` → `CEM 0x50` automatic Volcano gateway → `125k MS-CAN` (`0x09C050B8`, `0x1760E008`, `0x16801028`) → `DIM 0x51` signal unpackers → needles & LCD.
4. **Remote Key-Fob Unlock & Approach Lighting:** RF key-fob → `CEML SCI0 (11,364 bps)` → `CEML` wakes (`2 → 36 MHz` PLL) → `250k Inter-MCU` → `CEM 0x50` parking lamps + `CEML` smooth interior/footwell ramp + `125k MS-CAN` (`0x13F041BA`) → `DDM/PDM` door unlock & mirror puddle LEDs.
5. **Rain/Light Sensor (`RSM`) & Front Wiper (`WMM`):** `SWM 0x49` (HS-CAN `AUTO` mode) + `RSM` (`CEM LIN 1` RX, `9,615 bps`) → `CEM 0x50` arbitration → `CEM LIN 1` TX commands `WMM` wiper speed and drives low-beam MOSFET outputs.

---

## 4. Bidirectional `BCM 0x01 ↔ CEM 0x50` and `DIM 0x51 ↔ CEM 0x50 ↔ ECM 0x11` Flow

There is **no direct physical wire** between `DIM 0x51` and either `ECM 0x11` or `BCM 0x01`. **100%** of cross-bus communication between the powertrain/chassis (`500 kbps HS-CAN`) and the instrument cluster/body (`125 kbps MS-CAN`) is routed through **`CEM 0x50`**.

```mermaid
flowchart LR
    subgraph HS["500 kbps HS-CAN"]
        BCM["BCM 0x01 (ABS / DSTC)"]
        ECM["ECM 0x11 (EDC16C34 - TouCAN_A + TouCAN_B)"]
        ADM["ADM 0x0B (Eolys)"]
    end

    CEM["CEM 0x50 (MSCAN4 500k / MSCAN0 125k / MSCAN1 250k)"]

    subgraph MS["125 kbps MS-CAN"]
        DIM["DIM 0x51 (Instrument Cluster)"]
        CEML_MS["CEML 0x40 (MS-CAN)"]
    end

    BCM <-->|"0x02804026 / 0x1B2xxxxx / 0x1AE0092C"| CEM
    ECM <-->|"0x19A.. / 0x1AB.. / 0x1ED00002 / 0x00800006"| CEM
    BCM -.->|"Direct HS-CAN (0x02804026)"| ECM
    CEM <-->|"12 MS-TX → DIM / 0x0C505226 & 0x1EF00066"| DIM
    CEM <-->|"250k Inter-MCU"| CEML_MS
    CEM <-->|"0x1A200020 / 0x1B700030 (Fuel Level)"| ADM
```

### A. `BCM 0x01 (ABS / DSTC) ↔ CEM 0x50` (`500 kbps HS-CAN`)

- **Dual-Frame Speed & Validity (`BCM → CEM`):**
  - Primary frame **`0x02804026`**: `16-bit` wheel-derived vehicle speed at **`0.01 km/h`** resolution, primary validity flag, and brake/traction bits. **`ECM 0x11`** also subscribes directly to `0x02804026` on `HS-CAN` for cruise control, speed limiting, and torque calculations.
  - Secondary frame **`0x1B2xxxxx`**: secondary validity flag, ABS/DSTC warning lamps, and cluster fault text codes.
- **3-Sample Speed Filtering & Distribution (`CEM`):** `CEM` validates both `BCM` validity flags, averages **3 consecutive speed samples**, converts resolution from **`0.01 km/h` → `0.25 km/h` (`÷ 25`)**, and dispatches the filtered speed + validity state simultaneously to **`DIM 0x51`** (`125k MS-CAN 0x1760E008`) and **`CEML 0x40`** (`250k Inter-MCU 0x00200004`, for speed-sensitive comfort & locking functions).
- **3-Way Multiplexed `CarConfig` Broadcast (`CEM → BCM`):** `CEM` broadcasts configuration parameters concurrently on `HS-CAN 0x1AE0092C`, `MS-CAN 0x0E03D7F8`, and `Inter-MCU 0x00200004`. Because **tyre circumference** and **brake/DSTC variant** travel here, changing the tyre parameter in `CEM` without matching `BCM` calibration causes `BCM` to flag a DSTC/Anti-Skid configuration mismatch.

### B. `ECM 0x11 (Bosch EDC16C34 / MPC562)` Dual Parallel `TouCAN` Architecture

Because each `MPC562` TouCAN module provides only **16 hardware message buffers (MB)**, Bosch `EDC16C34` connects **two TouCAN controllers in parallel** on the same `500 kbps HS-CAN` bus (`21 RX + 10 TX` total hardware slots):

| Controller | Hardware Allocation | Key Frames |
| :--- | :--- | :--- |
| **`TouCAN_A`** | `6 TX + 10 RX = 16 MB` | TX: `0x00400021` (D2), `0x0090411E`, `0x09400004`, `0x18DAF110` (OBD-II), `0x19E00006`, `0x1B600002` • RX: `0x0100082C`, `0x0110483C`, `0x02804026 (BCM)`, `0x1B700030`, `0x18DA10F1`, `0x18DB33F1` |
| **`TouCAN_B`** | `4 TX + 11 RX = 15 MB` | TX: `0x00800006`, `0x0300410E`, `0x03800006`, `0x1ED00002` • RX: `0x000FFFFE` (D2), `0x1A200020`, `0x1AE0092C`, `0x1BA0493C`, `0x1BE0493C` |

- **`ECM → CEM → DIM` Telemetry:** Engine RPM (`0x19Axxxxx → 0x09C050B8`), coolant temperature (`0x1ABxxxxx → 0x16801028`, `raw = °C + 60`), instant fuel/cruise/DPF (`0x1ED00002 → 0x15B04028` & `0x09C050B8`), MIL/glow warnings (`0x00800006 → 0x03C3F7FC` & `0x1760E008`), alternator/oil alerts (`0x03800006`).
- **`DIM → CEM → ECM / ADM` Feedback:** `DIM` broadcasts (`0x0C505226` and `0x1EF00066`) plus `CEML` body inputs carry **fuel tank level**, **total odometer**, **ambient temperature**, and **parking brake / brake fluid status** back through `CEM` onto `HS-CAN` (`0x0100082C`, `0x0110483C`, `0x1A200020`, `0x1B700030`, `0x1DE00020`) to feed `ECM` DPF regeneration tracking and `ADM 0x0B` Eolys additive dosing.

---

## 5. `CEM` / `CEML` → `DIM 0x51` (`125 kbps MS-CAN`) & Instrument Cluster Architecture

`DIM 0x51` (`31296236`, `MC9S12HZ256`) exposes **`4` TX** and **`33` RX** slots on `125 kbps MS-CAN`, resolving incoming 29-bit CAN frames in O(1) time via a **9-bit Volcano RX hash table**:

- **`DIM` TX Frames (`4`):** `0x00600009` (D2 diagnostic response), `0x0C505226` (cluster → `CEM` → `ECM`), `0x1BF00000` (body/MS-CAN modules), `0x1EF00066` (odometer/fuel → `CEM` → `ECM`/`ADM`).
- **`CEM 0x50 → DIM 0x51` (`11` subscribed + `1` body broadcast):**
  - `0x03C3F7FC`, `0x043010B8`, `0x09C050B8` (13-bit RPM + validity), `0x0E03D7F8` (reverse gear & multiplexed `CarConfig`), `0x1093F7FC` (VIN broadcast), `0x1163F7FC` (`CarConfig` `20×7B` broadcast), `0x15B04028` (fuel/cruise/DPF/ABS), `0x16801028` (coolant temp, `raw - 60 = °C`), `0x1760E008` (11-bit speed `km/h * 4` + ABS speed validity), `0x18805048` (`SWM` steering buttons), `0x19F010FC` *(plus `0x1D604008` for non-DIM body modules)*.
- **`CEML 0x40 → DIM 0x51` (`7` subscribed + `1` body broadcast):**
  - `0x065373BA`, `0x0A90F698`, `0x13F041BA` (also drives `DDM/PDM` mirror puddle lamps), `0x16124008`, `0x1AD10068`, `0x1E30104A`, `0x1F600008` *(plus `0x1A621000` for non-DIM body modules)*.
- **OEM Cluster Signal Behavior:**
  - **ABS Speed Validity Gate:** `DIM` refuses to display a non-zero speed unless the accompanying `BCM` validity code indicates a valid reading; if invalid (e.g., stationary wheel-sensor timeout), the cluster forces displayed speed to `0 km/h`.
  - **OEM Coolant Gauge Center Plateau:** The factory coolant needle lookup curve holds the needle **completely flat at center (`90°C` position)** across normal operating temperatures (`~74–110°C` / `~82–115°C` depending on engine table) to prevent driver distraction from minor thermostat oscillations.

---

## 6. Lighting & Body Output Electrical Architecture + Physical Wiring Limits

Exterior and interior lighting across the P1 platform is split across **3 hardware driver layers**:

1. **`CEM 0x50` (Front Lighting & Reversing) — Current-Sensed MOSFET PWM + SPI High-Side Switches:**
   - **8-Channel Hardware PWM (`PWMDTY0..7`):** Left turn signal (front+rear), right turn signal (front+rear), right low beam (independent, current-sensed), left low beam (independent, current-sensed), left parking/position (front+rear), rear fog lamp (independent — driven by `CEM 0x50`), right parking/position + license plate lamps, and 1 spare channel.
   - **SPI Smart High-Side Power Switch:** Front fog lamps (L+R shared), high beams / flash-to-pass (L+R shared), reverse lamps (L+R shared), plus wiper/washer/defroster relays.
2. **`CEML 0x40` (Rear Brakes & Cabin Lighting) — PWM + Port Pins:**
   - Independent **left brake/stop** PWM, **right brake/stop** PWM, **cabin/cluster night dimmer rheostat** PWM, **16-bit theatre dome smooth-dimming** PWM, **3rd center brake lamp (`CHMSL`)**, **footwell lamps** (independent pin from dome), and **interior/glovebox/trunk `Battery Saver`** main feed.
3. **`DDM 0x43` / `PDM 0x45` (Door Modules via `125 kbps MS-CAN`):**
   - **Side mirror turn-signal repeaters**, **mirror puddle (welcome) lamps**, and **door warning / switch backlighting** are driven directly by the left/right door modules upon `MS-CAN` commands from `CEM`/`CEML`.

### 4 Physical Parallel Wiring Limits on Delphi `PJB_A (31254749)`

Four lamp groups share a **single electrical driver channel** on the PCB/harness and therefore always operate together at the hardware level:

1. **Front + Rear Turn Signals** share one MOSFET per side (Left: `PWMDTY0`, Right: `PWMDTY1`).
2. **Left + Right Front Fog Lamps** share one high-side switch channel.
3. **Left + Right Reverse Lamps** share one high-side switch channel.
4. **License Plate Lamps + Right Parking/Position Circuit** share `PWMDTY6`.

---

## 7. Infotainment Network (`ICM 0x54` · `IAM 0x72` · `AUD 0x6D` · `MOST`) & Broadcasts

```mermaid
flowchart LR
    SWM["SWM 0x49 (Steering Audio Controls)"]
    CEM["CEM 0x50 (500k HS ↔ 125k MS Gateway)"]
    CEML["CEML 0x40 (Ignition / Sleep / Dimmer)"]
    CCM["CCM 0x29 (Dual-Zone ECC Climate)"]
    PAM["PAM 0x63 (Rear Park Assist)"]
    DIM["DIM 0x51 (Cluster)"]

    subgraph MOST["MOST Fiber-Optic Ring (~22.5 Mbps)"]
        ICM["ICM 0x54 (Display / Buttons / MOST Master & Gateway)"]
        IAM["IAM 0x72 (CD / AM-FM Radio / AUX-USB)"]
        AUD["AUD 0x6D (External Multi-Ch. Amplifier → Speakers)"]
    end

    SWM -->|"500k HS-CAN (0x1B4xxxxx)"| CEM
    CEM -->|"MS-CAN 0x18805048"| ICM
    CEM -->|"0x18805048"| DIM
    CEM -->|"0x1163F7FC (20x7B CarConfig) & 0x1093F7FC (VIN)"| ICM
    CEM -->|"0x1163F7FC & 0x1093F7FC"| DIM
    CEML -->|"125k MS-CAN (Ignition / Battery Saver / Dimmer)"| ICM
    CEML -->|"125k MS-CAN (Dimmer)"| CCM
    CCM -->|"125k MS-CAN (Temp / Fan / Airflow)"| ICM
    PAM -->|"125k MS-CAN (Park Distance Graphic & Mute)"| ICM
    ICM <-->|"~22.5 Mbps MOST Fiber-Optic (incl. D2 Bridge)"| IAM
    IAM <-->|"~22.5 Mbps MOST Fiber-Optic"| AUD
    AUD <-->|"~22.5 Mbps MOST Fiber-Optic"| ICM
```

- **Steering Media Buttons (`SWM → CEM → ICM`):** `SWM 0x49` sends button states on `500k HS-CAN` (`0x1B4xxxxx`); `CEM` automatically routes them onto `125k MS-CAN` (`0x18805048`) for `ICM` and `DIM`.
- **OEM `CarConfig` Broadcast (`0x1163F7FC` on MS-CAN / `0x1BA0493C` on HS-CAN):** Streams the `140`-byte configuration payload in **`20 blocks × 7 bytes`** (`Byte[0] = 1..20`) to `ICM`, `DIM`, and `CCM`.
- **OEM `VIN` Broadcast (`0x1093F7FC` on MS-CAN / `0x1BE0493C` on HS-CAN):** Streams the 17-character VIN in `3 × 8-byte` frames for `MOST` theft-protection verification and cluster/module identity matching.
- **`MOST` Fiber-Optic Ring (`~22.5 Mbps`):** `ICM 0x54` acts as the **`MS-CAN ↔ MOST` gateway and ring master**, forwarding `D2` diagnostic queries from OBD-II to `IAM 0x72` (CD/tuner/AUX-USB) and `AUD 0x6D` (external multi-channel amplifier), displaying `CCM` climate graphics, and mixing `PAM` reverse park-assist distance screens/audio beeps.

### Infotainment-Related `CarConfig` Parameters

| `CarConfig` Byte | Functional Parameter |
| :--- | :--- |
| **Byte `12`** | Climate Control Module (`CCM` / `ECC`) type |
| **Byte `40`** | Display Language (`DIM` + `ICM`) |
| **Byte `53`** | Audio Equipment profile (base vs. external `MOST` amp `AUD 0x6D` *High Performance* / *Premium*) |
| **Byte `56`** | Trunk Subwoofer (`SUB`) presence |
| **Byte `57`** | Rear Park Assist (`PAM`) visual + audio integration |
| **Byte `87`** | Steering Wheel Module (`SWM`) audio/cruise controls |
| **Byte `99`** | Infotainment Theft Protection (`ITP`) status |

---

## 8. Related Open-Source Projects

- **[volvo-passthru-cem](https://github.com/AyemKaan/volvo-passthru-cem)** — Full 6-tab native C++ J2534 diagnostic, `CarConfig` & multi-ECU `RAM-SBL` suite (`CEM`, `CEML`, `DIM`, `ECM EDC16C34`).
- **[teensy4-dual-can-j2534](https://github.com/AyemKaan/teensy4-dual-can-j2534)** — Open-hardware Dual-CAN (`HS 500k` + `MS 125k` Pins 3/11) SAE J2534 PassThru adapter.
- **[volvo-passthru-mobile](https://github.com/AyemKaan/volvo-passthru-mobile)** — Android USB OTG companion app for Teensy 4.0 Dual-CAN Volvo diagnostics.
- **[Volvo-V50-1.6D-DV6TED4-EDC16C34](https://github.com/AyemKaan/Volvo-V50-1.6D-DV6TED4-EDC16C34)** — Volvo V50 1.6D Bosch `EDC16C34` switchable multimap research.

---

## 9. License & Mandatory Attribution (`GNU GPL-3.0 Section 7(b)`)

- **Author:** [Kaan Yıldırım (Ayem Kaan Yildirim)](https://kaanyildirim.com/) · [GitHub](https://github.com/AyemKaan) · [Repository](https://github.com/AyemKaan/volvo-p1-ecu-communication-architecture)
- **License:** Copyright (C) 2026 [Kaan Yıldırım](https://kaanyildirim.com/) — Licensed under the **GNU General Public License v3.0 (GPL-3.0)** (`SPDX-License-Identifier: GPL-3.0-or-later`). See [LICENSE](LICENSE).
- **Mandatory Attribution Notice (GNU GPL-3.0 Section 7(b)):** Any copy, fork, redistribution, or derivative work must visibly retain **`Kaan Yıldırım`**, **`https://kaanyildirim.com/`**, and **`https://github.com/AyemKaan/volvo-p1-ecu-communication-architecture`** in source headers, documentation, exported reports, and user interfaces (*Appropriate Legal Notices*). Removing attribution or closing the source terminates license rights. See [NOTICE](NOTICE).
