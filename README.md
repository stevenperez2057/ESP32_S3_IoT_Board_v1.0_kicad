# **ESP32_S3_IoT_Board_v1.0**

## **Project Summary**

This project is a custom **4-layer PCB designed and developed entirely in KiCad** for an ESP32-based IoT application.

The board was designed with a focus on **compact layout, reliable power distribution, signal integrity, grounding, and manufacturability**. The design incorporates dedicated power and ground layers, controlled routing practices, and a complete set of fabrication outputs suitable for PCB manufacturing.

The project includes the complete **schematic, PCB layout, Bill of Materials (BOM), and Gerber fabrication files**.

![ESP-S3 IoT Board](https://github.com/KaisBergaoui/ESP32_S3_IoT_Board_v1.0/blob/main/media/05%20-%20ESP32_S3_IoT_Board%20F.png)
![ESP-S3 IoT Board](https://github.com/KaisBergaoui/ESP32_S3_IoT_Board_v1.0/blob/main/media/06%20-%20ESP32_S3_IoT_Board%20B.png)

---

## **Key Features**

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

## **PCB Layer Stackup**

The board uses a **4-layer stackup** designed to provide a good balance between routing flexibility, power integrity, and signal integrity.

| Layer            | Function                                               |
| ---------------- | ------------------------------------------------------ |
| **L1 – Top**     | Components and high-priority signals                   |
| **L2 – Inner 1** | Solid GND plane                                        |
| **L3 – Inner 2** | Power distribution                                     |
| **L4 – Bottom**  | Signal routing                                         |

The dedicated internal ground plane provides a low-impedance return path for signals routed on the outer layers.

Ground stitching vias are used to connect the top and bottom copper pours to the internal ground plane.

---

## **Schematics**

Full Schematic file is provided under the **/schematic/** folder.

![PCB Layers](https://github.com/KaisBergaoui/ESP32_S3_IoT_Board_v1.0/blob/main/media/Schematics.jpg)


---

## **Manufacturing Files**

The repository contains the fabrication files required to manufacture the PCB, those files are provided under the **/gerber/** folder.

These include:

* Copper layers
* Solder mask layers
* Silkscreen layers
* Board outline
* Drill files
* Other required Gerber outputs

The Gerber files can be uploaded directly to a PCB manufacturer for fabrication after verifying the manufacturer's required file naming and layer conventions.

## **Bill of Materials**

A complete **Bill of Materials (BOM)** is included in **/bom/** folder.

The BOM provides component information required for assembly and sourcing, including:

* Reference designators
* Component values
* Part numbers
* Package/footprint information
* Manufacturer information where applicable

---

## **License**

This hardware project is released under the **MIT License**.
Feel free to modify and use it for personal or commercial projects.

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

