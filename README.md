# ⚡ Beyond_The_Schematic
### Embedded Hardware Design | PCB Design | Circuit Simulation | IoT Systems

Beyond_The_Schematic is a collection of electronics and embedded hardware design projects I developed and designed.

The repository documents the complete hardware design workflow, from electronic schematic development and circuit simulation to PCB layout, routing, design verification, and 3D visualization using **KiCad EDA 10.0.3**.

It includes four practical projects covering analog circuit simulation, USB-to-UART communication, ESP32-based microcontroller development, and IoT home automation hardware.

---

## 📌 Projects Overview

| Project | Project | Key Technologies |
|---|---|---|
|  1 | RC Low-Pass Filter Design & Simulation | KiCad, NGSpice, LTspice |
|  2 | USB-to-UART Converter PCB | CH340G, KiCad |
|  3 | ESP32 Development Board | ESP32-WROOM-32D, CH340C, KiCad |
|  4 | IoT Home Automation Controller | ESP32, ULN2003A, Relays, KiCad |

---

##   1: RC Low-Pass Filter Design & AC Simulation

**Objective:** Design an RC Low-Pass Filter using KiCad and analyze its frequency response through AC simulation.

### Design Specifications
- Circuit Type: RC Low-Pass Filter
- Input Voltage: 5V
- Resistance: 1 kΩ
- Capacitance: 100 nF
- Theoretical Cutoff Frequency: Approximately 1.59 kHz
- Simulation Tools: KiCad NGSpice and LTspice

### Implementation
- Created the RC filter schematic using KiCad Schematic Editor.
- Configured component values and circuit connections.
- Performed AC frequency sweep analysis from 10 Hz to 1 MHz.
- Analyzed output voltage and phase response.
- Compared the simulated response with theoretical filter characteristics.

### Results & Observations
- The circuit demonstrated low-pass filter characteristics.
- Low-frequency signals passed with minimal attenuation.
- Output attenuation increased beyond the cutoff frequency.
- The simulated cutoff frequency was approximately 1.59 kHz.

### Applications
- Audio signal filtering
- Noise reduction
- Signal conditioning
- Sensor interfacing
- Embedded system analog front-end circuits

---

##  2: USB-to-UART Converter PCB Design

**Objective:** Design a USB-to-UART converter PCB using the CH340G integrated circuit to enable serial communication between a computer and UART-enabled embedded devices.

### Components Used
- CH340G USB-to-UART converter IC
- USB Type-A connector
- 12 MHz crystal oscillator
- Resistors and capacitors
- UART RX/TX header pins
- 1×4 connector strips

### Implementation
- Designed the complete USB-to-UART converter schematic.
- Integrated the CH340G IC with USB data lines (D+ and D−).
- Connected the 12 MHz crystal oscillator and supporting passive components.
- Assigned appropriate component footprints.
- Developed the PCB layout with component placement and signal routing.
- Incorporated ground connections to improve signal integrity.
- Generated Gerber files as part of the fabrication workflow.
- Designed a panelized PCB layout containing multiple converter boards.

### Design Outputs
- Complete circuit schematic
- Individual PCB layout
- 3D PCB visualization
- Panelized PCB layout

### Applications
- Microcontroller programming
- UART-based debugging
- Serial communication
- Embedded system development

---

##   3: ESP32-WROOM-32D Development Board

**Objective:** Design a custom ESP32-WROOM-32D development board using KiCad, integrating power regulation, communication interfaces, display modules, and GPIO expansion.

### Components & Interfaces

| Component / Interface | Purpose |
|---|---|
| ESP32-WROOM-32D | Main microcontroller |
| LM2596S-5 | DC-DC buck conversion |
| CH340C | USB-to-UART communication |
| USB Interface | Programming and communication |
| UART | Serial debugging |
| I²C | Sensor and peripheral communication |
| VSPI | SPI-based peripheral interfacing |
| 16×2 LCD | Character display |
| 7-Segment Display | Numeric output |
| GPIO Headers | External hardware interfacing |
| Crystal Oscillator | Clock circuitry |
| Decoupling Capacitors | Power supply filtering |

### Implementation
- Designed the ESP32-WROOM-32D schematic with dedicated functional blocks.
- Implemented a 12V DC input and voltage regulation circuitry.
- Integrated USB-to-UART communication using the CH340C.
- Added UART, I²C, and VSPI interfaces.
- Incorporated GPIO expansion headers for external peripherals.
- Designed interfaces for a 16×2 LCD and seven-segment display.
- Developed a two-layer PCB layout.
- Positioned the ESP32 module near the PCB edge with a dedicated antenna keep-out region.
- Optimized component placement, power distribution, and signal routing.
- Performed Design Rule Checks (DRC) and 3D visualization.

### PCB Design Considerations
- Dedicated RF antenna clearance.
- Separation of power and signal routing.
- Proper decoupling capacitor placement.
- Accessible external connectors.
- Distributed ground connections.
- Compact component arrangement.

### Applications
- IoT development
- Smart home automation
- Wireless sensor networks
- Data acquisition systems
- Industrial monitoring
- Embedded system prototyping

---

##   4: IoT Home Automation Controller PCB Design

**Objective:** Design an ESP32-based home automation controller PCB integrating relay switching, digital and analog inputs, communication interfaces, temperature sensing, and analog output circuitry.

### Components Used

| Component | Function |
|---|---|
| ESP32-S | Main controller |
| XL1509 | 12V to 5V conversion |
| LM1117-3.3V | Voltage regulation |
| ULN2003A | Relay driver |
| 74HCT125 | Buffer IC |
| LM324 | Analog signal conditioning |
| TLC2262 | Analog output stage |
| CH340C | USB-to-UART converter |
| SP3232 | RS232 communication |
| EL357 | Optocoupler-based isolation |
| DS18B20 | Digital temperature sensing |
| SPDT Relays | Appliance switching |
| BAT54S | Input protection |

### Key Functional Modules

**1. Power Supply**
- 12V DC input.
- XL1509 switching regulator for 5V generation.
- LM1117 regulator for 3.3V supply.

**2. Relay Control**
- Four SPDT relay channels.
- ULN2003A Darlington driver.
- 74HCT125 buffer.
- ESP32-controlled appliance switching.

**3. Digital Inputs**
- Four optically isolated input channels.
- EL357 optocouplers.
- Pull-up resistors and LED status indicators.

**4. Analog Inputs**
- Support for 0–5V voltage signals.
- Support for 4–20mA current signals.
- LM324-based signal conditioning.
- BAT54S input protection.

**5. Communication Interfaces**
- CH340C USB-to-UART interface.
- SP3232 RS232 communication.
- 433 MHz RF transmitter/receiver interface.
- Infrared transmission and reception.

**6. Sensor & Analog Output Interfaces**
- DS18B20 digital temperature sensor.
- TLC2262-based analog output stage.
- 0–10V analog output for external control equipment.

### PCB Design & Verification
- Integrated multiple hardware modules into a unified schematic.
- Organized component placement for efficient routing.
- Separated analog and digital signal paths wherever possible.
- Used wider copper traces for power and relay output paths.
- Incorporated a continuous ground plane.
- Positioned decoupling capacitors near IC supply pins.
- Arranged external connectors along PCB edges.
- Performed Design Rule Checks (DRC).
- Inspected the board using KiCad's 3D Viewer.

**Verification Result:** The report documents no detected DRC violations and a completed 3D PCB visualization.

### Applications
- Smart home automation
- Appliance control
- Industrial monitoring
- Sensor-based automation
- IoT hardware systems

---

##  Tools & Technologies

| Category | Tools / Technologies |
|---|---|
| PCB Design | KiCad EDA 10.0.3 |
| Schematic Capture | KiCad Schematic Editor |
| PCB Layout | KiCad PCB Editor |
| Circuit Simulation | NGSpice, LTspice |
| 3D Visualization | KiCad 3D Viewer |
| Circuit Analysis | AC Analysis, Frequency Response |
| Microcontrollers | ESP32, ESP32-WROOM-32D |
| Communication | UART, USB, I²C, SPI, RS232 |
| Hardware Design | Component Selection, Footprint Assignment, PCB Routing |
| Verification | Design Rule Check (DRC) |

---

## 📂 Repository Structure

```text
CircuitForge/
│
├── README.md
│
├── Lab-1_RC-Low-Pass-Filter/
│   ├── Schematic/
│   ├── Simulation-Results/
│   └── README.md
│
├── Lab-2_USB-to-UART-Converter/
│   ├── Schematic/
│   ├── PCB-Layout/
│   ├── 3D-Visualization/
│   ├── Panelized-PCB/
│   └── README.md
│
├── Lab-3_ESP32-Development-Board/
│   ├── Schematic/
│   ├── PCB-Layout/
│   ├── 3D-Visualization/
│   └── README.md
│
└── Lab-4_IoT-Home-Automation/
    ├── Schematic/
    ├── PCB-Layout/
    ├── 3D-Visualization/
    └── README.md
```

---

##  Skills Demonstrated

- Electronic Circuit Design & Schematic Capture
- Printed Circuit Board (PCB) Design
- Multilayer Design Concepts and Two-Layer PCB Layout
- Component Selection and Footprint Assignment
- PCB Component Placement and Routing
- Power Supply Design and Voltage Regulation
- Analog and Digital Circuit Design
- SPICE-Based Circuit Simulation
- Microcontroller Hardware Integration
- UART, I²C, SPI and USB Interfaces
- Ground Plane Design and Signal Integrity
- Design Rule Check (DRC)
- Gerber Generation and PCB Panelization
- 3D PCB Visualization and Mechanical Verification

---

##  Learning Outcomes

Through these projects, I gained practical experience in the complete electronics design workflow, including schematic development, circuit simulation, component integration, PCB layout, routing, and design verification.

The projects provided hands-on exposure to analog electronics, communication interfaces, microcontroller hardware, power management, and IoT-based embedded systems.

---

##  Author

**Abhinav**



---

⭐ If you find these projects useful, feel free to explore the repository and connect!

