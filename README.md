# **ESP32_S3_IoT_Board_v1.0**

## Project Summary

This project is a custom **4-layer PCB designed and developed entirely in KiCad** for an ESP32-based IoT application.

The board was designed with a focus on **compact layout, reliable power distribution, signal integrity, grounding, and manufacturability**. The design incorporates dedicated power and ground layers, controlled routing practices, and a complete set of fabrication outputs suitable for PCB manufacturing.

The project includes the complete **schematic, PCB layout, Bill of Materials (BOM), and Gerber fabrication files**.

![ESP-S3 Compact Dev Board](https://github.com/KaisBergaoui/ESP32_S3_WROOM_1_Customized_Dev_Board/blob/main/Media/ESP32_S3_Customized_Dev_Board.jpg)
![ESP-S3 Compact Dev Board](https://github.com/KaisBergaoui/ESP32_S3_WROOM_1_Customized_Dev_Board/blob/main/Media/ESP32_S3_Customized_Dev_Board.jpg)

---

## 🔧 **Features**

### **Hardware Overview**

* **ESP32-S3-WROOM-1** module
* **4-Layer PCB**

  * **Layer 1 (Top):** High-speed & general signals
  * **Layer 2:** Solid **GND plane**
  * **Layer 3:** **Power plane** (3.3 V & 5 V)
  * **Layer 4 (Bottom):** Secondary signal routing
* **USB Type-C connector**
* **D3V3XA4B10LP** ESD protection IC for USB D+ / D− lines
* **Two buttons:**

  * **BOOT**
  * **EN / RESET**
* **Full GPIO breakout** via pin header (all ESP32-S3 I/O available)
* **Dedicated UART header** for easy serial communication
* **Three LEDs:**

  * **5 V power indicator**
  * **3.3 V power indicator**
  * **User LED (connected to GPIO2)** for hardware debugging

---

## 📐 **Board Dimensions**

* **35 mm × 23 mm**
* Optimized component placement and 4-layer routing for signal integrity and reduced EMI.

![PCB Layers](https://github.com/KaisBergaoui/ESP32_S3_WROOM_1_Customized_Dev_Board/blob/main/Media/PCB_L.jpg)


---

## 🛠️ **Getting Started**

### **Powering the Board**

* Via **USB-C** (recommended)
* Via **5V pin**
* Via **3.3V pin** (regulated)

### **Programming**

The board can be programmed using:

* **ESP-IDF**
* **Arduino IDE** (ESP32 platform)
* **PlatformIO**

USB-CDC is supported directly by the ESP32-S3—no external USB-to-UART needed.

---

## 🔌 **Pinout**

All GPIOs are exposed through a single pin header including:

* **All ESP32-S3 GPIOs**
* **GND**
* **3.3V**
* **5V**
  A separate 2-pin header provides:
* **TX**
* **RX**

-- Schematics 

Full Schematic file is provided under the **/schematic/** folder.

![PCB Layers](https://github.com/KaisBergaoui/ESP32_S3_WROOM_1_Customized_Dev_Board/blob/main/Media/Schematics.jpg)

---

## 🔒 **ESD & Signal Integrity**

The USB interface is protected using a **D3V3XA4B10LP** 4-channel ESD diode array.
The 4-layer design with continuous ground and power planes ensures:

* Low EMI
* Clean return paths
* Stable USB and RF performance

---

## 📦 **Fabrication**

* Gerber files are provided under the **/gerber/** folder.

* Bom file is provided under the **/bom/** folder.

---

## 📜 **License**

This hardware project is released under the **MIT License**.
Feel free to modify and use it for personal or commercial projects.

---

## ✨ **Contributing**

Issues, suggestions, and improvements are welcome!

---




# Custom 4-Layer ESP32 IoT PCB

## Project Summary

This project is a custom **4-layer PCB designed and developed entirely in KiCad** for an ESP32-based IoT application.

The board was designed with a focus on **compact layout, reliable power distribution, signal integrity, grounding, and manufacturability**. The design incorporates dedicated power and ground layers, controlled routing practices, and a complete set of fabrication outputs suitable for PCB manufacturing.

The project includes the complete **schematic, PCB layout, Bill of Materials (BOM), and Gerber fabrication files**.

---

## Key Features

* **Microcontroller:** ESP32-based IoT platform
* **PCB:** Custom 4-layer PCB designed in KiCad
* **Connectivity:** Wi-Fi and Bluetooth/BLE through the ESP32
* **Power Management:** Dedicated power regulation and distribution
* **USB Interface:** USB connectivity for power and/or programming
* **Expansion:** GPIO, communication interfaces, and peripheral connections
* **PCB Grounding:** Dedicated internal ground plane
* **Power Distribution:** Dedicated internal power layer
* **Ground Pour:** Top and bottom layer ground copper with stitching vias
* **Decoupling:** Local bypass/decoupling capacitors placed close to IC power pins
* **Manufacturing:** Complete Gerber and drill files prepared for fabrication

---

## PCB Layer Stackup

The board uses a **4-layer stackup** designed to provide a good balance between routing flexibility, power integrity, and signal integrity.

| Layer            | Function                                               |
| ---------------- | ------------------------------------------------------ |
| **L1 – Top**     | Components, high-priority signals, and GND copper pour |
| **L2 – Inner 1** | Solid GND plane                                        |
| **L3 – Inner 2** | Power distribution and selected signal routing         |
| **L4 – Bottom**  | Signal routing and GND copper pour                     |

The dedicated internal ground plane provides a low-impedance return path for signals routed on the outer layers.

Ground stitching vias are used to connect the top and bottom copper pours to the internal ground plane.

---

## PCB Design Highlights

### 1. Four-Layer Architecture

A 4-layer PCB was selected to provide improved routing density and electrical performance compared with a conventional 2-layer design.

The internal layers allow power and ground to be distributed efficiently while keeping important signal paths short and organized.

### 2. Dedicated Ground Plane

The second layer is maintained primarily as a **continuous ground plane**.

This provides:

* Low-impedance ground return paths
* Improved signal integrity
* Reduced signal loop area
* Better EMI performance
* Improved power integrity
* Easier decoupling and grounding

Special care was taken to avoid unnecessary interruptions or splits in the ground plane.

### 3. Top and Bottom Ground Pour

Ground copper zones were also implemented on the external layers where routing permitted.

These copper areas are connected to the internal ground plane using **GND stitching vias**, providing additional grounding and helping reduce ground impedance.

### 4. Power Distribution

Power rails are distributed through the internal power layer and dedicated routing areas.

The layout was designed to minimize unnecessary trace length and voltage drop between the power source, regulators, and loads.

### 5. Decoupling and Bypass Capacitors

Decoupling capacitors were placed close to the corresponding IC power pins to provide local transient current and reduce high-frequency supply noise.

Particular attention was given to the placement of capacitors around the ESP32 and other active components.

### 6. Component Placement

Components were strategically positioned according to their electrical and functional relationships.

The layout prioritizes:

* Short critical signal paths
* Short power connections
* Efficient return-current paths
* Compact routing
* Accessibility for assembly and testing
* Separation of sensitive and noisy circuitry

---

## Design Process

The PCB was developed using **KiCad**, following a complete schematic-to-fabrication workflow.

### Step 1 – Schematic Design

The complete electrical design was created in KiCad Schematic Editor.

Components, power rails, interfaces, and connectivity were defined before moving to PCB layout.

### Step 2 – PCB Layout

The schematic was transferred to the PCB editor and components were positioned according to functional blocks.

Routing was then performed with priority given to:

1. Power distribution
2. Grounding
3. Critical/high-speed signals
4. Communication interfaces
5. General GPIO and peripheral signals

### Step 3 – Ground and Power Planes

Dedicated internal layers were assigned for ground and power distribution.

Additional ground copper zones were added to the external layers and connected to the internal ground plane through stitching vias.

### Step 4 – Design Rule Checking

The PCB was checked using KiCad's **Electrical Rules Check (ERC)** and **Design Rules Check (DRC)** tools.

Clearance, connectivity, unconnected nets, footprint issues, and other manufacturing constraints were reviewed before generating fabrication files.

### Step 5 – Manufacturing Preparation

The final design was prepared for PCB fabrication, including:

* Gerber files
* Drill files
* Bill of Materials
* Schematic
* PCB layout

---

## Repository Contents

```text
├── schematic/
│   └── project schematic files
│
├── pcb/
│   └── KiCad PCB layout files
│
├── fabrication/
│   ├── Gerber files
│   └── Drill files
│
├── bom/
│   └── Bill of Materials
│
├── documentation/
│   └── Additional project documentation
│
└── README.md
```

---

## Manufacturing Files

The repository contains the fabrication files required to manufacture the PCB.

These include:

* Copper layers
* Solder mask layers
* Silkscreen layers
* Board outline
* Drill files
* Other required Gerber outputs

The Gerber files can be uploaded directly to a PCB manufacturer for fabrication after verifying the manufacturer's required file naming and layer conventions.

---

## Bill of Materials

A complete **Bill of Materials (BOM)** is included in the repository.

The BOM provides component information required for assembly and sourcing, including:

* Reference designators
* Component values
* Part numbers
* Package/footprint information
* Manufacturer information where applicable

---

## KiCad Design Files

The project was developed using **KiCad** and includes the editable design files.

The repository allows other engineers and makers to:

* Review the schematic
* Inspect the PCB layout
* Modify the design
* Generate updated fabrication files
* Reuse parts of the design in future projects

---

## Design Objectives

The main objectives of the PCB design were:

* Develop a compact 4-layer IoT PCB
* Maintain a continuous low-impedance ground reference
* Improve power distribution
* Minimize critical signal path lengths
* Reduce EMI and noise through proper grounding and routing
* Provide a manufacturable PCB layout
* Produce complete fabrication documentation
* Create a reusable and maintainable hardware design

---

## Tools Used

* **KiCad** – Schematic capture and PCB layout
* **KiCad DRC/ERC** – Electrical and manufacturing design verification
* **Gerber** – PCB fabrication output
* **BOM** – Component sourcing and assembly documentation

---

## Skills Demonstrated

This project demonstrates practical experience in:

* 4-layer PCB design
* Schematic capture
* PCB layout
* Component placement
* Power distribution
* Ground-plane design
* Ground stitching
* Signal routing
* Decoupling capacitor placement
* ESP32 hardware design
* Design for manufacturability (DFM)
* Design rule checking
* BOM preparation
* Gerber generation
* PCB fabrication preparation

---

## Project Status

**Completed**

The schematic, PCB layout, BOM, and fabrication files have been completed and prepared for manufacturing.

---

## License

This project is released under the **MIT License** unless otherwise specified.
