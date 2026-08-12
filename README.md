# **ESP32 S3 IoT Board v1.x**

## **Project Summary**

This project is a custom **4-layer PCB designed and developed entirely in KiCad** for an ESP32-based IoT application.

The board was designed with a focus on **compact layout, reliable power distribution, signal integrity, grounding, and manufacturability**. The design incorporates dedicated power and ground layers, controlled routing practices, and a complete set of fabrication outputs suitable for PCB manufacturing.

The project includes the complete **schematic, PCB layout, Bill of Materials (BOM), and Gerber fabrication files**.

![ESP-S3 IoT Board](https://github.com/KaisBergaoui/ESP32_S3_IoT_Board_v1.0/blob/main/media/05%20-%20ESP32_S3_IoT_Board%20F.png)
![ESP-S3 IoT Board](https://github.com/KaisBergaoui/ESP32_S3_IoT_Board_v1.0/blob/main/media/06%20-%20ESP32_S3_IoT_Board%20B.png)

---

## **Key Features**

* **Microcontroller:** ESP32-C3-02 SoC 
* **PCB:** Custom 4-layer PCB designed in KiCad
* **Connectivity:** Wi-Fi and Bluetooth/BLE through the ESP32 SoC
* **Power Inputs**:
  - USB-C connector for charging and data transfer.
  - LiPo battery connector with onboard charging circuitry.
* **Power Management:** TP4056 IC for single-cell Li-ion battery charging with thermal regulation and battery protection
* **Sensors and Modules:**
  - BME280: temperature, humidity, and pressure sensing.
  - TEMT6000: Ambient light.
  - Microphone with amplifier circuit0.
  - Mini SD card reader for data storage.
  - Flash memory for additional storage.
* **USB Interface:** USB connectivity for power and/or programming
* **Expansion:**
  - GPIO: 08, 18, 19
  - I2C
* **User Interface:**
  - Buttons: BOOT and RESET
  - LED indicators

## **Applications**

The PCB architecture makes the design suitable for a range of IoT, embedded, and data-logging applications, including:

 - IoT edge devices for environmental monitoring
 - Battery-powered data logging systems
 - Remote monitoring and sensing platforms
 - Wireless sensor nodes
 - Low-power embedded systems
 - Prototyping platforms for ESP32-based projects
 - Custom IoT product development and proof-of-concept platforms

## **PCB Layer Stackup**

The board uses a **4-layer stackup** designed to provide a good balance between routing flexibility, power integrity, and signal integrity.

| Layer            | Function                                               |
| ---------------- | ------------------------------------------------------ |
| **L1 – Top**     | Components and high-priority signals                   |
| **L2 – Inner 1** | Solid GND plane                                        |
| **L3 – Inner 2** | Power distribution                                     |
| **L4 – Bottom**  | Signal routing                                         |

The dedicated internal ground plane provides a low-impedance return path for signals routed on the outer layers.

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