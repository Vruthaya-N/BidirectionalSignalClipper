# Bidirectional Signal Clipper

A two-layer analog PCB designed using KiCad 10.0 to limit
both positive and negative voltage excursions of an input
signal using back-to-back Zener diodes.

## PCB Preview

![3D View](Images/Angled_View.png)

## Design Specifications

| Parameter | Specification |
|---|---|
| EDA Tool | KiCad 10.0 |
| Copper Layers | 2 |
| Zener Diodes | 3.3 V × 2 |
| Series Resistor | 2.2 kΩ |
| Mounting Technology | Through-hole |
| Ground Plane | Bottom Copper (B.Cu) |

## Working Principle

Two oppositely oriented Zener diodes limit the positive
and negative peaks of the input waveform. A series
resistor limits the current through the diodes.

## PCB Layout

![PCB Layout](Images/Final_PCB.png)

## Circuit Schematic

![Schematic](Images/Final_schematic.png)

## Project Files

- KiCad schematic, PCB layout and project files
- Gerber and drill files
- Bill of Materials (BOM)
- Electrical and Design Rule Check reports
- 3D PCB renders

## Project Status

PCB design and manufacturing file generation completed.
Physical fabrication and hardware testing are pending.
