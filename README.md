# Industrial Sensor Interface Board

**STM32-Based Mixed-Signal PCB | 4-Layer | KiCad**

This project is a 4-layer industrial-grade sensor interface PCB designed to handle multiple types of industrial signals and convert them into MCU-readable inputs using an STM32 microcontroller.

---
<p align="center">
  <img src="pcb-front.png" width="420">
</p>
## 📌 Overview

The board accepts a **24V DC input** and generates regulated **5V and 3.3V rails**. It supports multiple industrial signal types including:

- Analog voltage (0–10V)
- Current loop (4–20mA)
- Optocoupler-isolated digital signals (24V)

The design focuses on **noise immunity**, **signal integrity**, and **robust protection**, making it suitable for industrial automation environments.

---

## ⚙️ Key Features

- 24V DC input with:
  - Fuse protection
  - Reverse polarity protection
- Buck converter (LM2596): 24V → 5V
- LDO regulator (AMS1117-3.3): 5V → 3.3V
- STM32 microcontroller with SWD debug interface
- 2× Analog inputs (0–10V)
- 2× Current loop inputs (4–20mA)
- 2× Optocoupler-isolated digital inputs (24V)
- 1× Logic input (0–10V)
- 4-layer PCB for improved signal integrity

---

## 🎯 Design Objectives

- Support multiple industrial signal types on a single board
- Ensure stable power and low-noise operation
- Provide proper protection against faults and transients
- Maintain electrical isolation for high-voltage inputs

---

## 🧩 System Architecture

The design is divided into functional blocks:

| Block | Function |
|------|--------|
| Power Input Stage | 24V input, fuse, reverse polarity protection |
| Buck Converter | 24V → 5V conversion |
| LDO Regulator | 5V → 3.3V conversion |
| MCU Core | STM32 processing unit |
| Analog Front End | Voltage scaling and filtering |
| Current Loop Inputs | Current-to-voltage conversion |
| Digital Inputs | Optocoupler isolation |
| Logic Input | Scaled voltage input |

---

## 🔋 Power Design

### Input Stage
- Screw terminal (24V input)
- Fuse for overcurrent protection
- MOSFET for reverse polarity protection

### Buck Converter
- IC: LM2596
- Inductor: 33 µH
- Schottky diode
- Input/output filtering capacitors

### LDO Regulator
- IC: AMS1117-3.3
- Output: 3.3V for MCU and logic

---

## 🧠 MCU Core

- STM32 microcontroller (3.3V operation)
- Decoupling capacitors on all VDD pins

### SWD Debug Interface
| Signal | Pin |
|--------|----|
| SWDIO | PA13 |
| SWCLK | PA14 |
| RESET | PF2 |

---

## 📥 Inputs

### Analog Inputs (0–10V)
- Voltage divider (20k / 10k)
- RC filter (100 nF)

| Channel | Pin |
|--------|----|
| AIN1 | PA0 |
| AIN2 | PA1 |

---

### Current Loop Inputs (4–20mA)
- 165 Ω shunt resistor
- RC filter (100 nF)

| Channel | Pin |
|--------|----|
| IIN1 | PB0 |
| IIN2 | PB1 |

---

### Digital Inputs (24V, Isolated)
- PC817 optocouplers
- Current limiting resistor
- 10k pull-up resistor

| Channel | Pin |
|--------|----|
| DIN1 | PC6 |
| DIN2 | PC7 |

---

### Logic Input (0–10V)

| Channel | Pin |
|--------|----|
| LIN1 | PD2 |

---

## 🧵 PCB Design

### Routing Strategy

| Net Type | Trace Width |
|----------|------------|
| 24V / Switching | 1.0 mm |
| Power Rails (5V / 3.3V) | 0.5 mm |
| Signals | 0.25 mm |

### Grounding

- Continuous ground plane for low impedance return paths
- Ground stitching vias placed near:
  - Power components
  - MCU
  - Input connectors

---

## 📦 Manufacturing Outputs

Located in `/fabrication/`:

- Gerber files
- Drill files
- Bill of Materials (CSV)

---

## ✅ Verification

- ERC (Electrical Rules Check): Passed  
- DRC (Design Rules Check): Passed  

---

## 📚 Lessons Learned

- Switching regulator layout is highly sensitive to loop area → minimize it to reduce EMI
- Industrial inputs require careful scaling, filtering, and protection
- Hierarchical schematics improve modularity and readability
- Optocouplers provide reliable isolation for high-voltage inputs

---

## 🛠 Tools Used

- KiCad (schematic capture & PCB layout)

---

## 👤 Author

**Ronit Shah**
