**bin EXE windows**

https://github.com/max4i/geiger_counter_gps/releases/tag/1.1

# 🚀 Geiger Counter - GPS Radiation Mapping System for Military Training WOT.

In the Polish Army known as **DOSIMETER**

Three mounting types allow attaching the Geiger Counter under TAROT, MARK4 drones and fixed-wing aircraft.
Weight approx. 300g.

![Project Banner](jpg/1.jpg)

Amateur radiation mapping system integrated with GPS technology and openmaps. 
Real-time environmental monitoring with GPS positioning and wireless data transmission.

## 📖 Project Description

The system combines Geiger-Müller tube, GPS module and wireless communication to create interactive radiation maps in real-time. Designed for environmental monitoring, scientific research, contamination reconnaissance and educational purposes.
Built using simple and inexpensive Geiger counter from AliExpress.

![Hardware Setup](jpg/13.jpg)

## ✨ Main Features

- **📡 Radiation Measurement** - Range 0.01-100 μSv/h with precise monitoring
- **🛰️ Precise GPS Positioning** - Real-time coordinates with OLED 128x32 or 128x64 display
- **📶 Two Data Transmission Options**:
  1. HC-12 (range up to 3 km)
  2. LoRa D02 (range up to 12 km)
- **🗺️ Real-time Mapping** - Interactive graphical interface
- **💾 Data Export** - CSV and KML formats for analysis
- **🎯 Automatic Map Generation** - Color-coded radiation levels

![Application Interface](jpg/2.jpg)

**System Calibration**

The system has been calibrated based on readings from the National Atomic Energy Agency (POLAND)
https://monitoring.paa.gov.pl/maps-portal/

## 🛠️ Hardware Components

### Basic Components
- **Arduino Nano** - Main controller
- **Geiger-Müller Tube** (radiationD cajoe)
- **GPS Module** - any NMEA 4800 speed
- **OLED Display** 128x32/64
- **Wireless Module** HC-12 or LoRa D02 1200 speed !!!
- **Power Supply** LiPo 3.7V
- **Powerbank module** (step up to 5V)
- **USB interface** for PC type CH340. Fixed speed 1200.

![Hardware Details](jpg/6.jpg)

### Connection Diagram
GM Tube → Pin 2 (INT)
GPS → Pins 4,5 Arduino Nano
OLED → I2C (A4,A5) HC-12/LoRa → UART

text

## 🚀 Quick Start

DODANO

Nowe oprogramowanie windows

![Software Setup](jpg/new.jpg)

- Geiger counter
- Radiation mapping
- Arduino radiation detector
- GPS dosimeter
- Drone radiation monitoring
- Open source radiation detector
- DIY Geiger counter
- WOT Trening szkolenie
