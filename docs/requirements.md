# 📋 System Requirements

Requirements for the AgreaTech soil analysis system, as defined in Chapter 4 of the [manuscript](AgreaTech-Manuscript.pdf).

## Functional requirements

| # | Area | The system shall… |
|---|---|---|
| 1 | **Soil data collection** | Collect real-time soil data (moisture, temperature, pH, EC, NPK) from the RS485 5-in-1 sensor, converting RS485 to TTL for the ESP32 |
| 2 | **Power activation** | Include a power switch the user turns on to start operation; stay on while the switch is on |
| 3 | **Bluetooth connection** | Be discoverable over Bluetooth so a mobile device can pair and retrieve real-time data |
| 4 | **Data validation** | Check completeness, consistency, format and range; notify the user of invalid data; re-validate corrected data |
| 5 | **Data processing** | Classify soil type from pH, moisture and nutrient content; handle processing errors with instructions; allow re-processing |
| 6 | **Error handling** | Detect anomalies, explain how to resolve them, and guide the user to check the sensor or contact support |
| 7 | **Real-time transmission** | Send processed soil data and crop recommendations to the E-Tusok app over Bluetooth |
| 8 | **User interaction** | Display live moisture, temperature, pH and nutrient levels in the app, plus error notifications |
| 9 | **Power management** | Run from USB power with low power consumption |
| 10 | **Local storage** | Store all collected and analysed data locally in SQLite — no internet required |

## Non-functional requirements (design targets)

| Category | Requirement |
|---|---|
| ⚡ **Performance** | Process data and produce recommendations within **5 s** of valid sensor data; establish Bluetooth within **10 s** of power-on; real-time data without noticeable delay |
| 🛡️ **Reliability** | Run **8+ hours** on a single power cycle; handle up to **95%** of valid requests without error; detect sensor malfunctions |
| 🙂 **Usability** | Physical power switch; minimal-effort Bluetooth pairing; intuitive app needing no technical knowledge; clear, actionable error messages |
| 📈 **Scalability** | Support additional sensors without major hardware change; allow up to **5** mobile devices connected at once |
| 🔐 **Security** | Encrypt wireless communication between ESP32 and app; protect Bluetooth with pairing and encryption; store no sensitive personal data |
| 📱 **Compatibility** | Work with common Android phones that support Bluetooth and with the latest E-Tusok app version |

> These are **design targets** from the requirements analysis. Measured results are in
> [`testing-and-results.md`](testing-and-results.md).
