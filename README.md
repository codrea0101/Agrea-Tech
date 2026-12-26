# ⚙️ Firmware (ESP32)

This folder holds the **ESP32 firmware** for the AgreaTech device.

## Responsibilities

1. Read moisture, temperature, pH, EC, nitrogen, phosphorus and potassium from the **RS485 5-in-1 soil sensor** through the **RS485-to-TTL module**.
2. Validate readings for completeness, consistency, format and range.
3. Send the data to the **E-Tusok** app over **Bluetooth**.

## Hardware connections

Wire the board as shown in the [schematic](../assets/diagrams/schematic.png):

- ESP32-DevKitC ↔ RS485-to-TTL module ↔ 5-pin soil sensor
- Battery / USB power through an SPST power switch

## Build & flash

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) (or PlatformIO) with ESP32 board support.
2. Open the firmware sketch from this folder.
3. Select **ESP32 Dev Module**, choose the correct port, and upload.
4. Power the device and confirm the **LED blinks**, then pair your phone over Bluetooth.

> Place the firmware source files in this folder before submitting the repository.
