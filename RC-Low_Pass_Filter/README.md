
# Project 1: RC Low-Pass Filter Design & AC Simulation

### Circuit Design | Schematic Capture | SPICE Simulation | Frequency Response Analysis

##  Overview

This project focuses on designing and simulating an RC Low-Pass Filter using **KiCad EDA 10.0.3** and its integrated NGSpice simulator.

The circuit was developed to understand the frequency-dependent behavior of passive filters and analyze how an RC network attenuates high-frequency signals while allowing low-frequency signals to pass.

AC analysis was performed to study the frequency response and validate the theoretical cutoff frequency against simulation results.

##  Objectives

- Design an RC Low-Pass Filter schematic.
- Perform AC analysis using the integrated SPICE simulator.
- Analyze circuit behavior across a range of frequencies.
- Compare theoretical and simulated frequency responses.

##  Tools & Technologies

- **KiCad EDA 10.0.3** – Schematic design and circuit simulation.
- **NGSpice** – Integrated SPICE simulation.
- **LTspice** – Circuit simulation and analysis.

##  Circuit Specifications

| Component | Value |
|---|---|
| Voltage Source (V1) | 5V |
| Resistor (R1) | 1 kΩ |
| Capacitor (C1) | 100 nF |
| Ground | GND |
| Circuit Type | RC Low-Pass Filter |

##  Theoretical Background

An RC Low-Pass Filter allows low-frequency signals to pass through while attenuating high-frequency signals.

Where:

- R = Resistance (Ω)
- C = Capacitance (F)

For the designed circuit:

- R = 1000 Ω
- C = 100 × 10⁻⁹ F

Therefore:

The circuit passes frequencies below approximately 1.59 kHz with relatively low attenuation, while frequencies above the cutoff experience increasing attenuation.

##  Design & Simulation Procedure

1. Installed and configured KiCad EDA.
2. Created a new electronic design project.
3. Opened the Schematic Editor.
4. Added the voltage source, resistor, capacitor, and ground symbols.
5. Connected the components to construct the RC Low-Pass Filter.
6. Assigned component values and defined the output node (Vout).
7. Opened the integrated SPICE simulator.
8. Configured AC Analysis.
9. Set the frequency sweep from 10 Hz to 1 MHz.
10. Selected 100 points per decade.
11. Executed the simulation and analyzed the frequency response.

##  Simulation Configuration

| Parameter | Value |
| Analysis Type | AC Analysis |
| Start Frequency | 10 Hz |
| Stop Frequency | 1 MHz |
| Points per Decade | 100 |


##   Circuit Design

![RC Low-Pass Filter](4a.png)
![RC Low-Pass Filter](4_1.png)
![RC Low-Pass Filter]5_1.png)
![RC Low-Pass Filter](5_4.png)
![RC Low-Pass Filter](5_6.png)


##  Results & Observations

![RC Low-Pass Filter](Image 1.png)
![RC Low-Pass Filter](Tran.png)
![RC Low-Pass Filter](Waveform.png)
![RC Low-Pass Filter](image 2.png)

The AC simulation demonstrated the expected low-pass filter characteristics.

- Output voltage remained nearly constant at lower frequencies.
- Attenuation increased as the input frequency increased.
- The cutoff frequency was approximately 1.59 kHz.
- Beyond the cutoff frequency, the output gain decreased significantly.

The simulation results demonstrated the theoretical behavior of the designed RC Low-Pass Filter.

##  Applications

- Audio signal filtering
- Signal conditioning
- Noise reduction
- Sensor interfacing
- Embedded system analog front-end circuits

##  Project Contents

- RC Low-Pass Filter schematic
- Circuit simulation configuration
- AC frequency response plots
- Simulation results and observations

##  Learning Outcomes

This experiment provided practical experience in electronic schematic design, component configuration, SPICE-based circuit simulation, and frequency response analysis.

It also established a foundation for understanding analog circuit behavior and validating electronic designs through simulation before hardware implementation.

---
