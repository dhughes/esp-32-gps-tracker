# ESP32 GPS Tracker Project - Complete Build Plan

## PROJECT OVERVIEW

### Goals
Build a car GPS tracker using ESP32-S3-Touch-LCD-1.28 that automatically records GPS tracks to CSV files for later conversion to GPX format. The device plugs into the car's USB port and starts recording immediately when the car starts.

### System Behavior
1. **Power On**: Device powers up when USB connected (car starts)
2. **GPS Acquisition**: Wait for GPS fix before starting recording (yellow display)
3. **Recording**: Continuously log GPS data to timestamped CSV file (green display)
4. **Signal Loss**: Pause recording during tunnels/parking garages (orange display)
5. **Signal Recovery**: Resume recording when GPS signal returns
6. **Power Loss**: Safely close files when car shuts off (supercapacitor backup)

### Display States

| State | Background Color | Display Content | Description |
|-------|-----------------|-----------------|-------------|
| **ACQUIRING** | 🟡 Yellow | "Acquiring GPS..." + Satellite count | Waiting for initial GPS fix |
| **RECORDING** | 🟢 Green | Lat, Lon, Speed, Precision, "● REC" | Actively recording to file |
| **SIGNAL_LOST** | 🟠 Orange | Last position + "Signal Lost" | Waiting for signal return |
| **ERROR** | 🔴 Red | Error message | Hardware/SD card failure |

### Display Layout (240x240 Round LCD)
```
╭─────────────────╮
│   GPS TRACKER   │ ← Title (24px)
│                 │
│  37.7749°N      │ ← Latitude (18px)
│ 122.4194°W      │ ← Longitude (18px)
│                 │
│   45 mph        │ ← Speed (16px)
│   ±3m  8 sats   │ ← Precision & Satellites (12px)
│                 │
│     ● REC       │ ← Recording indicator (14px)
╰─────────────────╯
```

### Data Format
CSV files with headers:
```csv
timestamp,latitude,longitude,altitude,speed_kmh,satellites,hdop
2025-01-17T14:30:22Z,37.774900,-122.419400,10.5,45.2,8,1.2
2025-01-17T14:30:23Z,37.775000,-122.419300,10.6,45.5,8,1.2
```

File naming: `trip_YYYYMMDD_HHMMSS.csv`

---

## HARDWARE BUILD GUIDE

### Shopping List

#### Required Components
| Component | Quantity | Estimated Cost | Notes |
|-----------|----------|----------------|-------|
| ESP32-S3-Touch-LCD-1.28 | 1 | OWNED | Waveshare board with 1.28" round display |
| NEO-6M GPS Module with antenna | 1 | $10-15 | Alternative: NEO-8M ($20-25) for better accuracy |
| MicroSD Card Breakout Module | 1 | $3-5 | Must support 3.3V operation |
| 1F 5.5V Supercapacitor | 1 | $3 | For power-loss protection |
| 1N4007 Diode | 1 | $0.10 | Prevents reverse current |
| 10kΩ Resistor (1/4W) | 1 | $0.05 | For voltage divider |
| 4.7kΩ Resistor (1/4W) | 1 | $0.05 | For voltage divider |
| MicroSD Card | 1 | $5-10 | Any size, must be FAT32 formatted |
| SH1.0 6-pin cable | 1-2 | $2-5 | Extra cable for GPIO access |

#### Wire and Consumables
| Item | Quantity | Notes |
|------|----------|-------|
| 22-26 AWG hookup wire | 6 colors × 2ft | Red, black, yellow, green, blue, white |
| 60/40 Rosin core solder | 1 spool | 0.6-0.8mm diameter |
| Heat shrink tubing | Assorted | 2mm, 3mm, 5mm diameters |
| Electrical tape | 1 roll | For cable management |

#### Tools Required
| Tool | Essential? | Notes |
|------|------------|-------|
| Soldering iron (15-25W) | ✅ | Temperature controlled preferred |
| Wire strippers | ✅ | For 22-26 AWG wire |
| Flush cutters | ✅ | For clean wire cuts |
| Multimeter | ✅ | For testing connections |
| Helping hands/PCB holder | 🔶 | Very helpful for beginners |
| Heat gun or lighter | 🔶 | For heat shrink tubing |

### Module Identification Guide

#### ESP32-S3-Touch-LCD-1.28
```
Top View (Screen facing up):
┌─────────────────┐
│   ○   SCREEN    │ ← Power LED
│       240×240   │
│      TOUCH      │
│                 │
│    [USB-C]      │ ← USB-C connector (bottom)
└─────────────────┘

Side View:
┌─SH1.0 Port─┐ ← 6-pin GPIO connector (left side)
│ 1 2 3 4 5 6 │
└─────────────┘

SH1.0 Pin Assignment:
Pin 1: 3.3V (Red wire in cable)
Pin 2: GND (Black wire)
Pin 3: GPIO0
Pin 4: GPIO1  ← GPS RX (from GPS TX)
Pin 5: GPIO2  ← GPS TX (to GPS RX)
Pin 6: GPIO3
```

#### NEO-6M GPS Module
```
Top View (antenna connector up):
     [Antenna Connector]
           ↑
    ┌─────────────┐
    │  NEO-6M     │
    │             │
    │   [Chip]    │
    │             │
    │ VCC RX TX GND │ ← Connection pins
    └─────────────┘

Pin Functions:
VCC: 3.3V power input (RED wire)
RX:  Receive data from ESP32 (GREEN wire)
TX:  Transmit data to ESP32 (YELLOW wire)  
GND: Ground (BLACK wire)
```

#### MicroSD Card Module
```
Front View (SD socket facing you):
    ┌───[SD Card Slot]───┐
    │                    │
    │    [Voltage Reg]   │
    │                    │
    │ GND VCC MISO MOSI SCK CS │ ← Connection pins
    └────────────────────┘

Pin Functions:
GND:  Ground (BLACK wire)
VCC:  3.3V power (RED wire)
MISO: Master In, Slave Out (BLUE wire)
MOSI: Master Out, Slave In (WHITE wire)
SCK:  Serial Clock (PURPLE wire)
CS:   Chip Select (GRAY wire)
```

### Complete Wiring Diagram

```
                    ESP32-S3-Touch-LCD-1.28
                    ┌─────────────────────┐
                    │                     │
USB 5V ──┬── Diode ─┤ VIN                 │
         │          │                     │
         │          │ SH1.0 Connector     │
    Supercap+       │ Pin 1: 3.3V ●─────┬─┤ ← To GPS VCC & SD VCC
         │          │ Pin 2: GND  ●─────┼─┤ ← To GPS GND & SD GND
         │          │ Pin 3: GPIO0●─────┼─┤ ← To SD CS
      Voltage       │ Pin 4: GPIO1●─────┼─┤ ← To GPS RX
      Divider       │ Pin 5: GPIO2●─────┼─┤ ← To GPS TX
         │          │ Pin 6: GPIO3●─────┼─┤ ← To SD SCK
         │          │                   │ │
         │          │ ADC Pin     ●─────┘ │ ← Voltage Monitor
    Supercap-       │ GND         ●───────┤
         │          │                     │
        GND         └─────────────────────┘
                             │
     ┌─────────────────────────┼─────────────────────────────┐
     │                         │                             │
GPS Module                  SD Card Module              Power Circuit
┌──────────┐              ┌─────────────┐               ┌──────────┐
│ VCC   TX │ Yellow       │ GND     CS  │ Gray          │ USB 5V   │
│  ●     ● │◄─────────────┤  ●       ● │◄──────────────┤    +     │
│          │              │             │               │    │     │
│  ●     ● │ Green        │ VCC    SCK  │ Purple        │   Diode  │
│ RX   GND │◄─────────────┤  ●       ● │◄──────────────┤    │     │
└──────────┘              │             │               │    +     │
    │    │                │ MISO  MOSI  │ Blue    White │ Supercap │
    │    │                │  ●       ● │◄──────────────┤    │     │
    │    │                └─────────────┘               │   GND    │
    │    └─────────────────────────────────────────────┤    -     │
    └──────────────────────────────────────────────────┘          │
                                                       └──────────┘
```

### Detailed Assembly Instructions

#### Step 1: Prepare Your Workspace
1. **Clear a clean, well-lit area** for assembly
2. **Heat up your soldering iron** to 350°C (660°F)
3. **Test your multimeter** - check continuity mode works
4. **Gather all components** and verify you have everything
5. **Format the microSD card** as FAT32 on your computer

#### Step 2: Prepare Wires
You'll need the following wires (cut to 15cm/6" length):

| Wire Color | Purpose | Connect From | Connect To |
|------------|---------|--------------|------------|
| RED | GPS Power | SH1.0 Pin 1 | GPS VCC |
| BLACK | GPS Ground | SH1.0 Pin 2 | GPS GND |
| YELLOW | GPS Data Out | SH1.0 Pin 4 | GPS TX |
| GREEN | GPS Data In | SH1.0 Pin 5 | GPS RX |
| RED | SD Power | SH1.0 Pin 1 | SD VCC |
| BLACK | SD Ground | SH1.0 Pin 2 | SD GND |
| BLUE | SD Data | SH1.0 Pin 3 | SD MISO |
| WHITE | SD Data | SH1.0 Pin 6 | SD MOSI |
| PURPLE | SD Clock | SH1.0 Pin ? | SD SCK |
| GRAY | SD Select | SH1.0 Pin 0 | SD CS |

**Wire Preparation:**
1. **Cut 10 pieces of wire**, each 15cm (6 inches) long
2. **Strip 5mm** of insulation from both ends
3. **Tin the wire ends** with a small amount of solder
4. **Test your work** - tinned wires should look shiny, not burnt

#### Step 3: Create SH1.0 Breakout Cable

The ESP32 comes with one SH1.0 cable, but you need multiple connections. You'll create a breakout:

1. **Take the SH1.0 cable** that came with your ESP32
2. **Carefully cut the individual wires** on the loose end
3. **Strip each wire** back 5mm
4. **Test each wire** with a multimeter for continuity to the connector
5. **Label each wire** with tape according to the pin layout

**SH1.0 Wire Colors (standard cable):**
- Pin 1 (3.3V): Red
- Pin 2 (GND): Black  
- Pin 3 (GPIO0): Yellow
- Pin 4 (GPIO1): Green
- Pin 5 (GPIO2): Blue
- Pin 6 (GPIO3): White

#### Step 4: Wire GPS Module

1. **Identify GPS module pins** using the diagram above
2. **Solder RED wire** from SH1.0 Pin 1 to GPS VCC
3. **Solder BLACK wire** from SH1.0 Pin 2 to GPS GND
4. **Solder YELLOW wire** from SH1.0 Pin 4 to GPS TX
5. **Solder GREEN wire** from SH1.0 Pin 5 to GPS RX

**Important GPS Wiring Notes:**
- GPS TX goes to ESP32 RX (Pin 4)
- GPS RX goes to ESP32 TX (Pin 5)
- This is a "crossover" connection - TX to RX, RX to TX

**Testing GPS Wiring:**
```
1. Plug SH1.0 connector into ESP32
2. Power on ESP32 via USB
3. Use multimeter to verify:
   - 3.3V between GPS VCC and GND
   - No short circuits
4. GPS LED should light up (may be dim indoors)
```

#### Step 5: Wire SD Card Module

1. **Identify SD module pins** using the diagram above
2. **Share power from GPS** - solder SD VCC to same 3.3V point
3. **Share ground from GPS** - solder SD GND to same GND point
4. **Solder data wires:**
   - BLUE wire: SH1.0 Pin 3 to SD MISO
   - WHITE wire: SH1.0 Pin 6 to SD MOSI  
   - PURPLE wire: SH1.0 Pin ? to SD SCK
   - GRAY wire: SH1.0 Pin 0 to SD CS

**Testing SD Card Wiring:**
```
1. Insert formatted microSD card
2. Power on ESP32 via USB
3. Use multimeter to verify:
   - 3.3V between SD VCC and GND
   - No short circuits on data lines
4. SD module LED may light up briefly
```

#### Step 6: Power Protection Circuit

**Components needed:**
- 1N4007 diode
- 1F 5.5V supercapacitor
- 10kΩ resistor
- 4.7kΩ resistor

**Circuit diagram:**
```
USB 5V ──►│──┬── To ESP32 VIN
   (Diode)   │
             ├── Supercap+ (1F)
             │
             ├── 10kΩ ──┬── To ADC pin
             │          │
            GND     4.7kΩ ── GND
             │          
        Supercap-       
```

**Assembly steps:**
1. **Identify diode polarity** - stripe indicates cathode (output side)
2. **Solder diode** between USB 5V and supercapacitor positive
3. **Connect supercapacitor negative** to ground
4. **Create voltage divider** with 10kΩ and 4.7kΩ resistors
5. **Connect voltage monitor** to available ADC pin

**Testing Power Circuit:**
```
1. Connect USB cable (ESP32 powered off)
2. Measure voltage across supercapacitor - should rise to ~4.3V
3. Disconnect USB - voltage should decay slowly
4. Measure ADC voltage - should be 5V × (4.7kΩ/(10kΩ+4.7kΩ)) = ~1.6V
```

#### Step 7: Final Assembly and Testing

**Physical layout suggestions:**
1. **Mount ESP32** in a small project box or 3D printed case
2. **Secure GPS module** with antenna wire accessible
3. **Protect connections** with heat shrink tubing
4. **Add strain relief** for USB cable
5. **Label all connections** for future troubleshooting

**Final connection test:**
```
1. Visual inspection - no loose wires or short circuits
2. Power test - ESP32 display lights up
3. GPS test - module LED active (test near window)
4. SD test - card inserted and detected
5. Voltage test - all power rails correct
```

---

## SOFTWARE IMPLEMENTATION GUIDE

### Development Environment Setup

**PlatformIO Configuration (platformio.ini):**
```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
monitor_speed = 115200
upload_speed = 921600

; Library dependencies
lib_deps = 
    mikalhart/TinyGPSPlus@^1.0.3
    bodmer/TFT_eSPI@^2.5.34
    
; Build flags for TFT_eSPI configuration
build_flags = 
    -DUSER_SETUP_LOADED=1
    -DGC9A01_DRIVER=1
    -DTFT_WIDTH=240
    -DTFT_HEIGHT=240
    -DTFT_MISO=-1
    -DTFT_MOSI=11
    -DTFT_SCLK=10
    -DTFT_CS=9
    -DTFT_DC=8
    -DTFT_RST=12
    -DTFT_BL=40
    -DLOAD_GLCD=1
    -DLOAD_FONT2=1
    -DLOAD_FONT4=1
    -DLOAD_FONT6=1
    -DLOAD_FONT7=1
    -DLOAD_FONT8=1
    -DLOAD_GFXFF=1
    -DSMOOTH_FONT=1
    -DSPI_FREQUENCY=27000000
    -DSPI_READ_FREQUENCY=20000000
```

### Project File Structure and Contents

#### config.h - Hardware Configuration
```cpp
// Purpose: Define all pin assignments and system constants
// Key contents:
#ifndef CONFIG_H
#define CONFIG_H

// GPS Module pins (via SH1.0 connector)
#define GPS_RX_PIN 1  // GPIO1 - connects to GPS TX
#define GPS_TX_PIN 2  // GPIO2 - connects to GPS RX
#define GPS_BAUD 9600

// SD Card pins (software SPI)
#define SD_CS_PIN   0  // GPIO0
#define SD_MOSI_PIN 6  // GPIO6 
#define SD_MISO_PIN 3  // GPIO3
#define SD_SCK_PIN  4  // GPIO4

// Power monitoring
#define POWER_MONITOR_PIN A0  // ADC pin for voltage divider
#define POWER_LOSS_THRESHOLD 1.0  // Voltage threshold for power loss

// Display colors (16-bit RGB565)
#define COLOR_ACQUIRING 0xFFE0  // Yellow
#define COLOR_RECORDING 0x07E0  // Green
#define COLOR_SIGNAL_LOST 0xFD20  // Orange
#define COLOR_ERROR 0xF800  // Red
#define COLOR_TEXT 0xFFFF  // White
#define COLOR_BACKGROUND 0x0000  // Black

// Timing constants
#define GPS_TIMEOUT_MS 300000  // 5 minutes to get initial fix
#define SIGNAL_LOST_TIMEOUT_MS 5000  // 5 seconds to declare signal lost
#define FILE_SYNC_INTERVAL_MS 30000  // Sync file every 30 seconds
#define DISPLAY_UPDATE_INTERVAL_MS 1000  // Update display every second

// Buffer sizes
#define GPS_BUFFER_SIZE 512
#define SD_WRITE_BUFFER_SIZE 512

#endif
```

#### gps_handler.h - GPS Module Interface
```cpp
// Purpose: Handle all GPS communication and data parsing
// Key functions:
// - initGPS() - Initialize UART communication
// - updateGPS() - Read and parse GPS data  
// - hasValidFix() - Check if GPS has position fix
// - getLatitude(), getLongitude(), getSpeed(), etc. - Data accessors
// - getTimestamp() - Get GPS time in ISO format
// - getSatelliteCount() - Number of satellites in view
// - getHDOP() - Horizontal dilution of precision

// Implementation notes:
// - Uses TinyGPSPlus library for NMEA parsing
// - Handles GPS time conversion to ISO 8601 format
// - Validates fix quality before reporting data
// - Tracks fix acquisition and loss events
// - Buffers incoming serial data efficiently
```

#### sd_handler.h - SD Card Operations
```cpp
// Purpose: Manage all SD card file operations
// Key functions:
// - initSD() - Initialize SD card and file system
// - createNewFile() - Create timestamped CSV file with headers
// - writeGPSData() - Append GPS data to current file
// - closeCurrentFile() - Safely close and sync file
// - getFileStatus() - Check SD card and file status
// - handleSDError() - Error recovery and reporting

// CSV file format:
// "timestamp,latitude,longitude,altitude,speed_kmh,satellites,hdop"
// "2025-01-17T14:30:22Z,37.774900,-122.419400,10.5,45.2,8,1.2"

// Implementation notes:
// - Uses software SPI for SD communication
// - Implements write buffering for efficiency
// - Handles SD card removal/insertion
// - Creates unique filenames: trip_YYYYMMDD_HHMMSS.csv
// - Validates writes and handles errors gracefully
// - Periodic file sync to prevent data loss
```

#### display_handler.h - LCD Display Management
```cpp
// Purpose: Control the 240x240 round LCD display
// Key functions:
// - initDisplay() - Initialize TFT display and graphics
// - setBackgroundColor() - Change display state color
// - updateGPSDisplay() - Show current GPS data
// - showAcquiringScreen() - Display while waiting for GPS
// - showErrorScreen() - Display error messages
// - animateRecordingIndicator() - Blink recording dot

// Display zones (240x240 round screen):
// - Top: Title "GPS TRACKER" (y: 20-40)
// - Upper: Latitude display (y: 60-80) 
// - Center: Longitude display (y: 85-105)
// - Lower: Speed display (y: 130-150)
// - Info: Precision & satellites (y: 160-175)
// - Bottom: Recording indicator (y: 200-220)

// Implementation notes:
// - Uses TFT_eSPI library for graphics
// - Only updates changed display elements (reduce flicker)
// - Handles text sizing and positioning for round display
// - Implements smooth color transitions
// - Manages display power and backlight
```

#### power_monitor.h - Power Loss Detection
```cpp
// Purpose: Monitor USB power and handle power loss
// Key functions:
// - initPowerMonitor() - Setup ADC for voltage monitoring
// - checkPowerStatus() - Read USB voltage via voltage divider
// - isPowerLost() - Detect if power has been disconnected
// - handlePowerLoss() - Emergency shutdown procedure
// - getSupercapVoltage() - Monitor backup power level

// Implementation notes:
// - Monitors USB 5V through voltage divider (10kΩ + 4.7kΩ)
// - Detects power loss when voltage drops below threshold
// - Triggers emergency file closure and display shutdown
// - Uses supercapacitor for ~5 seconds backup power
// - Implements graceful shutdown to prevent data loss
```

#### main.cpp - Core Application Logic
```cpp
// Purpose: Main program loop and state machine
// State machine implementation:

enum SystemState {
    INIT,           // Hardware initialization
    ACQUIRING,      // Waiting for GPS fix
    RECORDING,      // Actively recording GPS data
    SIGNAL_LOST,    // GPS signal lost, waiting for recovery
    POWER_LOSS,     // Power lost, emergency shutdown
    ERROR           // Hardware error state
};

// Main loop pseudo-code:
void loop() {
    // Read GPS data
    gps.update();
    
    // Check power status
    if (power.isPowerLost()) {
        state = POWER_LOSS;
        handlePowerLoss();
        return;
    }
    
    // State machine
    switch (state) {
        case INIT:
            if (initializeHardware()) {
                state = ACQUIRING;
                display.showAcquiringScreen();
            } else {
                state = ERROR;
            }
            break;
            
        case ACQUIRING:
            if (gps.hasValidFix()) {
                createNewFile();
                state = RECORDING;
                display.setBackgroundColor(COLOR_RECORDING);
            }
            display.updateSatelliteCount();
            break;
            
        case RECORDING:
            if (gps.hasValidFix()) {
                sd.writeGPSData();
                lastValidFix = millis();
            } else if (millis() - lastValidFix > SIGNAL_LOST_TIMEOUT_MS) {
                state = SIGNAL_LOST;
                display.setBackgroundColor(COLOR_SIGNAL_LOST);
            }
            display.updateGPSData();
            break;
            
        case SIGNAL_LOST:
            if (gps.hasValidFix()) {
                state = RECORDING;
                display.setBackgroundColor(COLOR_RECORDING);
                lastValidFix = millis();
            }
            display.showSignalLostMessage();
            break;
            
        case POWER_LOSS:
            sd.closeCurrentFile();
            display.showShutdownMessage();
            while (power.supercapHasPower()) {
                delay(100);  // Wait for clean shutdown
            }
            break;
            
        case ERROR:
            display.showErrorScreen();
            // Attempt recovery every 10 seconds
            if (millis() - lastErrorTime > 10000) {
                state = INIT;
            }
            break;
    }
    
    // Periodic maintenance
    if (millis() - lastSyncTime > FILE_SYNC_INTERVAL_MS) {
        sd.syncCurrentFile();
        lastSyncTime = millis();
    }
    
    // Update display
    if (millis() - lastDisplayUpdate > DISPLAY_UPDATE_INTERVAL_MS) {
        display.refresh();
        lastDisplayUpdate = millis();
    }
}

// Key implementation details:
// - Non-blocking operations only
// - Robust error handling and recovery
// - Efficient memory usage (no dynamic allocation)
// - Watchdog timer for system reliability
// - Clean separation of concerns between modules
```

### Testing Procedures

#### Hardware Testing
1. **Continuity Test**: Verify all connections with multimeter
2. **Power Test**: Confirm 3.3V and 5V rails are stable
3. **GPS Test**: Verify GPS module gets satellite fix near window
4. **SD Test**: Confirm SD card initialization and file creation
5. **Display Test**: Verify all display states and colors work
6. **Power Loss Test**: Disconnect USB and verify clean shutdown

#### Software Testing  
1. **Compilation Test**: Verify code compiles without errors
2. **Upload Test**: Confirm code uploads to ESP32 successfully
3. **Serial Monitor Test**: Check debug output during operation
4. **GPS Acquisition Test**: Time GPS fix acquisition
5. **File Creation Test**: Verify CSV files are created correctly
6. **Data Recording Test**: Confirm GPS data is written properly
7. **Signal Loss Test**: Cover GPS antenna and verify behavior
8. **Power Loss Test**: Disconnect power during recording

#### Integration Testing
1. **Indoor Test**: Verify system behavior without GPS signal
2. **Window Test**: Test GPS acquisition near window
3. **Car Test**: Full system test in actual vehicle
4. **Drive Test**: Record actual driving trip
5. **Tunnel Test**: Verify signal loss/recovery behavior
6. **Long Drive Test**: Test multiple hours of recording

---

## POST-PROCESSING TOOLS

### CSV to GPX Converter (csv_to_gpx.py)

```python
#!/usr/bin/env python3
"""
Convert GPS tracker CSV files to GPX format
Handles incomplete files and signal gaps gracefully
Usage: python csv_to_gpx.py input.csv output.gpx
"""

import csv
import xml.etree.ElementTree as ET
from datetime import datetime
import sys
import os

def csv_to_gpx(csv_file, gpx_file):
    """Convert CSV GPS data to GPX format"""
    
    # Create GPX root structure
    gpx = ET.Element("gpx")
    gpx.set("version", "1.1")
    gpx.set("creator", "ESP32 GPS Tracker")
    
    trk = ET.SubElement(gpx, "trk")
    name = ET.SubElement(trk, "name")
    name.text = os.path.splitext(os.path.basename(csv_file))[0]
    
    trkseg = ET.SubElement(trk, "trkseg")
    
    # Read CSV data
    points_added = 0
    with open(csv_file, 'r') as f:
        reader = csv.DictReader(f)
        
        for row in reader:
            try:
                # Validate data
                lat = float(row['latitude'])
                lon = float(row['longitude'])
                
                # Skip invalid coordinates
                if lat == 0.0 and lon == 0.0:
                    continue
                    
                # Create track point
                trkpt = ET.SubElement(trkseg, "trkpt")
                trkpt.set("lat", str(lat))
                trkpt.set("lon", str(lon))
                
                # Add elevation if available
                if 'altitude' in row and row['altitude']:
                    ele = ET.SubElement(trkpt, "ele")
                    ele.text = row['altitude']
                
                # Add timestamp
                if 'timestamp' in row and row['timestamp']:
                    time = ET.SubElement(trkpt, "time")
                    time.text = row['timestamp']
                
                points_added += 1
                
            except (ValueError, KeyError) as e:
                print(f"Skipping invalid row: {e}")
                continue
    
    # Write GPX file
    tree = ET.ElementTree(gpx)
    tree.write(gpx_file, encoding='utf-8', xml_declaration=True)
    
    print(f"Converted {points_added} points to {gpx_file}")

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print("Usage: python csv_to_gpx.py input.csv output.gpx")
        sys.exit(1)
    
    csv_file = sys.argv[1]
    gpx_file = sys.argv[2]
    
    csv_to_gpx(csv_file, gpx_file)
```

### Batch Processing Script (process_all_trips.py)

```python
#!/usr/bin/env python3
"""
Process all CSV files in a directory to GPX format
Usage: python process_all_trips.py /path/to/csv/files
"""

import os
import sys
from csv_to_gpx import csv_to_gpx

def process_directory(input_dir):
    """Process all CSV files in directory"""
    
    csv_files = [f for f in os.listdir(input_dir) if f.endswith('.csv')]
    
    if not csv_files:
        print("No CSV files found in directory")
        return
    
    print(f"Found {len(csv_files)} CSV files")
    
    for csv_file in csv_files:
        csv_path = os.path.join(input_dir, csv_file)
        gpx_file = csv_file.replace('.csv', '.gpx')
        gpx_path = os.path.join(input_dir, gpx_file)
        
        try:
            csv_to_gpx(csv_path, gpx_path)
        except Exception as e:
            print(f"Error processing {csv_file}: {e}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python process_all_trips.py /path/to/csv/files")
        sys.exit(1)
    
    input_dir = sys.argv[1]
    process_directory(input_dir)
```

---

## TROUBLESHOOTING GUIDE

### Common Hardware Issues

#### GPS Module Not Working
**Symptoms**: No satellite fix, GPS LED not blinking
**Checks**:
1. Verify 3.3V power at GPS VCC pin
2. Check TX/RX connections are not swapped
3. Ensure GPS antenna is connected properly
4. Test with GPS module near window or outdoors
5. Check baud rate is set to 9600

**Solutions**:
- Move to location with clear sky view
- Check for loose connections
- Verify GPS module with known working setup

#### SD Card Not Detected
**Symptoms**: File creation fails, SD initialization error
**Checks**:
1. Verify SD card is formatted as FAT32
2. Check 3.3V power at SD module VCC
3. Test SD card in computer
4. Verify SPI connections are correct
5. Check for short circuits on data lines

**Solutions**:
- Try different SD card
- Check SPI pin assignments match code
- Verify SD module supports 3.3V operation

#### Display Shows Wrong Colors/Scrambled
**Symptoms**: Display works but colors wrong or corrupted
**Checks**:
1. Verify TFT_eSPI library configuration
2. Check display connections to ESP32
3. Confirm correct display driver (GC9A01)
4. Test with simple display example code

**Solutions**:
- Reconfigure TFT_eSPI User_Setup
- Check for loose display connections
- Verify ESP32 board variant is correct

#### Power Loss Protection Not Working
**Symptoms**: Files corrupted when power disconnected
**Checks**:
1. Verify supercapacitor voltage reaches ~4.3V
2. Check diode orientation (stripe = cathode)
3. Test voltage divider output at ADC pin
4. Confirm power monitoring code is working

**Solutions**:
- Check supercapacitor polarity
- Verify diode is not damaged
- Test voltage divider calculation

### Common Software Issues

#### Code Won't Compile
**Symptoms**: Build errors in PlatformIO
**Checks**:
1. Verify all libraries are installed
2. Check platformio.ini configuration
3. Confirm ESP32 board selection
4. Check for syntax errors in code

**Solutions**:
- Clean build directory and rebuild
- Update PlatformIO and libraries
- Check library compatibility versions

#### GPS Data Not Being Written
**Symptoms**: GPS works but no CSV file created
**Checks**:
1. Check serial monitor for GPS data
2. Verify SD card initialization
3. Confirm file creation code is called
4. Check for SD card write errors

**Solutions**:
- Add debug prints to identify issue
- Test SD card writing separately
- Verify GPS fix is actually obtained

#### Display Flickering or Slow Updates
**Symptoms**: Display updates are choppy or slow
**Checks**:
1. Check display update frequency settings
2. Verify SPI communication speed
3. Confirm adequate power supply
4. Check for excessive serial output

**Solutions**:
- Reduce display update frequency
- Optimize display code to update only changed elements
- Remove unnecessary serial debug output

### System Integration Issues

#### High Power Consumption
**Symptoms**: Device gets hot, battery drains quickly
**Checks**:
1. Check for short circuits
2. Verify component power ratings
3. Monitor current consumption
4. Check for infinite loops in code

**Solutions**:
- Add proper power management
- Implement sleep modes when appropriate
- Check all connections for shorts

#### Data File Corruption
**Symptoms**: CSV files unreadable or incomplete
**Checks**:
1. Verify SD card quality and speed
2. Check file sync frequency
3. Test power loss protection
4. Confirm proper file closing

**Solutions**:
- Use higher quality SD card
- Increase file sync frequency
- Improve power loss detection
- Add data validation during writes

#### GPS Fix Takes Too Long
**Symptoms**: GPS acquisition takes more than 5 minutes
**Checks**:
1. Verify GPS antenna connection
2. Check for GPS module firmware issues
3. Test in different locations
4. Confirm clear sky view available

**Solutions**:
- Use GPS module with better sensitivity
- Add external GPS antenna
- Check for nearby interference sources
- Try different GPS module (NEO-8M vs NEO-6M)

---

## PROJECT COMPLETION CHECKLIST

### Hardware Assembly ✓
- [ ] All components purchased and verified
- [ ] Workspace prepared with proper tools
- [ ] ESP32 board tested and functional
- [ ] GPS module wired and tested
- [ ] SD card module wired and tested
- [ ] Power protection circuit assembled
- [ ] All connections tested with multimeter
- [ ] Physical assembly secured and protected

### Software Development ✓
- [ ] PlatformIO project created and configured
- [ ] All header files created with proper interfaces
- [ ] Main application logic implemented
- [ ] Code compiled successfully
- [ ] Code uploaded to ESP32
- [ ] Basic functionality tested
- [ ] Error handling implemented
- [ ] Power loss protection tested

### Testing and Validation ✓
- [ ] Indoor testing (no GPS) completed
- [ ] Window testing (GPS acquisition) completed
- [ ] Vehicle testing (actual driving) completed
- [ ] Signal loss testing (tunnels) completed
- [ ] Power loss testing completed
- [ ] Long duration testing completed
- [ ] Data integrity verified
- [ ] Post-processing tools tested

### Documentation ✓
- [ ] Build instructions verified accurate
- [ ] Code documentation complete
- [ ] Troubleshooting guide tested
- [ ] User operation instructions written
- [ ] Post-processing workflow documented

### Final Deployment ✓
- [ ] Device installed in vehicle
- [ ] USB power connection verified
- [ ] Initial recording test successful
- [ ] Data retrieval process confirmed
- [ ] GPX conversion workflow tested
- [ ] System ready for regular use

---

## CONCLUSION

This comprehensive plan provides everything needed to build a reliable GPS tracker using the ESP32-S3-Touch-LCD-1.28 board. The design prioritizes:

- **Reliability**: Robust error handling and power loss protection
- **Simplicity**: Clear assembly instructions for non-experts
- **Efficiency**: Optimized for low power and memory usage
- **Usability**: Intuitive visual feedback and easy data retrieval

The CSV-based data format ensures compatibility with mapping software while minimizing processing overhead on the ESP32. The post-processing tools provide easy conversion to standard GPX format for use with any GPS application.

**Key Success Factors:**
1. Follow wiring instructions precisely
2. Test each component individually before final assembly
3. Use quality components (SD card, GPS module)
4. Verify power protection circuit is working
5. Test thoroughly before vehicle installation

**Expected Performance:**
- GPS fix acquisition: 30-60 seconds (cold start)
- Recording accuracy: ±3-5 meters typical
- File size: ~1MB per hour of driving
- Power consumption: <500mA @ 5V
- Operating temperature: -10°C to +70°C

With proper assembly and testing, this GPS tracker will provide years of reliable service for vehicle tracking applications.