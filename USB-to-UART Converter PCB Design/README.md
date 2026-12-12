
# Project 2: USB-to-UART Converter PCB Design

### USB Communication | CH340G | Schematic Design | PCB Layout | 3D Visualization

## Overview

This project focuses on designing a USB-to-UART converter PCB using the CH340G integrated circuit. The board provides an interface between a computer's USB port and UART-enabled devices, including microcontrollers and embedded development boards.

The complete design process includes schematic capture, component selection, PCB layout, routing, 3D visualization, Gerber generation, and PCB panelization using KiCad EDA 10.0.3.

## Hardware Components

- CH340G USB-to-UART converter IC
- USB Type-A connector
- 12 MHz crystal oscillator
- Capacitors and resistors
- UART RX/TX header pins
- 1×4 burg strips

## Design and Implementation

### 1. Schematic Design

The schematic connects the CH340G IC with the USB interface, crystal oscillator, supporting passive components, and UART header pins.

![USB-to-UART Converter PCB Design](Schematic.png)

### 2. PCB Layout

The schematic was converted into a physical PCB layout. Components were placed and electrical connections were routed, with a ground plane incorporated into the design.

![USB-to-UART Converter PCB Design](PCB_Layout.png)

### 3. 3D Visualization

The 3D view provides a representation of the completed PCB, showing component placement, the USB connector, CH340G IC, and UART header.

![USB-to-UART Converter PCB Design](3D_Layout.png)

### 4. Panelized PCB Layout

The individual PCB design was panelized to arrange multiple converter boards within a single manufacturing layout.

![USB-to-UART Converter PCB Design](PCB_Panelised.png)

## Design Verification and Manufacturing

- Assigned appropriate footprints to the schematic components.
- Completed PCB component placement and routing.
- Added a ground plane to improve signal integrity and reduce electrical noise.
- Performed Design Rule Checks (DRC) to verify the PCB layout.
- Generated Gerber files for manufacturing.
- Prepared a panelized PCB layout.

## Tools Used

- KiCad EDA 10.0.3

## Skills Demonstrated

- Electronic schematic capture
- USB-to-UART interface design
- CH340G integration
- PCB component placement and routing
- Ground plane implementation
- 3D PCB visualization
- Design Rule Checking (DRC)
- Gerber generation and PCB panelization

## Conclusion

The project resulted in a compact USB-to-UART converter PCB designed around the CH340G IC. It provided practical experience in hardware design, PCB development, design verification, and preparation for PCB manufacturing.

--
