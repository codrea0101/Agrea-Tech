<div align="center">

<img src="assets/banner.svg" alt="AgreaTech – Soil Analysis System for Intelligent Crop Recommendation" width="100%"/>

<br/>

[![Capstone](https://img.shields.io/badge/Capstone-BSIT%202024--2025-2e7d32?style=for-the-badge)](#-the-team)
[![Hardware](https://img.shields.io/badge/MCU-ESP32-e7352c?style=for-the-badge&logo=espressif&logoColor=white)](#-hardware)
[![Sensor](https://img.shields.io/badge/Sensor-RS485%205--in--1-1565c0?style=for-the-badge)](#-hardware)
[![Connectivity](https://img.shields.io/badge/Link-Bluetooth-0082fc?style=for-the-badge&logo=bluetooth&logoColor=white)](#-how-it-works)
[![App](https://img.shields.io/badge/App-E--Tusok%20(Android)-3ddc84?style=for-the-badge&logo=android&logoColor=white)](#-the-e-tusok-app)
[![Storage](https://img.shields.io/badge/Storage-SQLite%20(offline)-003b57?style=for-the-badge&logo=sqlite&logoColor=white)](#-the-e-tusok-app)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

### 🌱 Plug a sensor into the soil. Get the right crops on your phone.

**AgreaTech** measures soil **moisture, pH, temperature, electrical conductivity and NPK** in real time,
then recommends crops that fit the soil — built for **AGREA Farm** in Cawit, Boac, Marinduque.

[**Overview**](#-overview) ·
[**How it works**](#-how-it-works) ·
[**Hardware**](#-hardware) ·
[**App**](#-the-e-tusok-app) ·
[**Results**](#-results) ·
[**Docs**](#-documentation) ·
[**Team**](#-the-team)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [How It Works](#-how-it-works)
- [System Architecture](#-system-architecture)
- [Hardware](#-hardware)
- [The E-Tusok App](#-the-e-tusok-app)
- [Crop Recommendation](#-crop-recommendation)
- [Results](#-results)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Limitations & Future Work](#-limitations--future-work)
- [Documentation](#-documentation)
- [The Team](#-the-team)
- [License & Citation](#-license--citation)

---

## 🌾 Overview

AGREA Farm grows more than ten crops — bell pepper, green chili, squash, lettuce, cabbage, mustard greens,
eggplant, tomato, bitter gourd and cucumber. Yields vary a lot from crop to crop, and the farm's own survey
points to **soil quality** (nutrient imbalance and acidity from the nearby sea) as a likely cause.

Checking the soil today is slow and manual:

| Problem found at AGREA Farm | What the survey showed |
|---|---|
| ⏱️ Classifying land takes too long | **100%** of respondents spend about an hour per round |
| 🛠️ Manual methods | **90%** blamed a lack of innovation / manual methods |
| 🍅 Crop–soil mismatch | Farmers reported **tomato** as *not* compatible with the farm's soil (5–8 kg harvest vs. 20 kg for squash and bitter gourd) |
| 🧪 Only experts can read test-kit results | Colorimetric kits need specialist interpretation and take hours to days |

**AgreaTech replaces that workflow** with a sensor probe, an ESP32 and a phone app. A farmer pushes the probe
into the soil, taps **Predict**, and gets crop suggestions plus a planting strategy — no lab, no paper records.

<div align="center">
<img src="assets/diagrams/accuracy-and-functionality.png" alt="From data collection to crop recommendation" width="85%"/>
<br/><sub><b>Data collection → Bluetooth transmission → E-Tusok analysis → crop recommendation</b></sub>
</div>

---

## ✨ Key Features

| | Feature | Details |
|---|---|---|
| 📡 | **Real-time soil sensing** | Moisture, temperature, pH, electrical conductivity (EC), nitrogen, phosphorus, potassium from one 5-in-1 RS485 probe |
| 🧠 | **Intelligent crop recommendation** | Soil readings are matched against crop requirement profiles to suggest suitable crops |
| 🌿 | **Planting strategy** | Season, soil type, spacing, planting depth, watering, fertilizer, soil covering and pest control per crop |
| 📲 | **Bluetooth + Android app** | ESP32 streams readings to the **E-Tusok** app — no internet needed |
| 🗂️ | **Offline history** | Every successful prediction is saved in a local **SQLite** database and can be reviewed later |
| ✅ | **Data validation** | Incomplete or invalid readings block prediction and show a clear message instead of a wrong answer |
| 💸 | **Affordable** | Fixed price of **₱7,296** per unit — within the ₱5,000–₱15,000 range of market soil-sensor systems |

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A["🌱 Soil"] --> B["RS485 5-in-1<br/>Soil Sensor"]
    B -->|RS485| C["RS485-to-TTL<br/>Module"]
    C -->|TTL / UART| D["ESP32<br/>Microcontroller"]
    D -->|Bluetooth| E["📱 E-Tusok App"]
    E --> F{"Data<br/>complete?"}
    F -- No --> G["Prompt to<br/>re-collect"]
    G --> E
    F -- Yes --> H["Soil analysis +<br/>crop recommendation"]
    H --> I[("SQLite<br/>history")]
    H --> J["🌾 Planting strategy"]
```

1. **Power on** the device (USB power bank or battery, via the power switch).
2. The **RS485 5-in-1 sensor** reads moisture, temperature, pH, EC and NPK from the soil.
3. A **TTL converter module** turns the RS485 signal into logic levels the **ESP32** can read.
4. The ESP32 validates the data and sends it over **Bluetooth** to the **E-Tusok** app.
5. The app checks the readings are complete, **recommends crops**, shows a **planting strategy**, and saves the result to **history**.

<details>
<summary><b>📈 Full system flowchart</b> (click to expand)</summary>
<br/>
<div align="center">
<img src="assets/diagrams/flowchart-developed-system.png" alt="Flowchart of the developed system" width="90%"/>
</div>
</details>

---

## 🏗️ System Architecture

<div align="center">
<img src="assets/diagrams/system-architecture.png" alt="AgreaTech system architecture" width="85%"/>
<br/><sub><b>Soil sensor → TTL module → ESP32 (with power switch) → Bluetooth → E-Tusok app</b></sub>
</div>

| Layer | Component | Role |
|---|---|---|
| **Sensing** | RS485 5-in-1 soil sensor | Measures moisture, temperature, pH, EC, N, P, K |
| **Signal conversion** | RS485-to-TTL module | Makes sensor output readable by the ESP32 |
| **Processing** | ESP32 | Collects and validates readings; Bluetooth link to the phone |
| **Power** | Power switch + USB / 3.7 V battery | User-controlled on/off |
| **Application** | E-Tusok Android app | Display, crop recommendation, planting strategy, history |
| **Storage** | SQLite (on the phone) | Offline history of predictions |

---

## 🔌 Hardware

### Components

| Component | Purpose |
|---|---|
| **ESP32 (DevKitC)** | Main microcontroller with built-in Bluetooth |
| **RS485 5-in-1 soil sensor** | Moisture · temperature · pH · EC · NPK |
| **RS485-to-TTL converter module** | Signal-level conversion between sensor and ESP32 |
| **Power switch** | Turns the device on and off |
| **3.7 V battery + charger / USB power** | Powers the unit (a micro-USB power bank is used in the field) |
| **PCB, casing, wires** | Assembly and protection |

### Schematic

<div align="center">
<img src="assets/diagrams/schematic.png" alt="Schematic diagram" width="85%"/>
<br/><sub><b>ESP32-DevKitC ↔ TTL module ↔ 5-pin sensor, with battery and SPST switch</b></sub>
</div>

### Why ESP32 and the 5-in-1 sensor?

| | ESP32 | Arduino Uno |
|---|---|---|
| Processor | 32-bit dual-core, 240 MHz | 8-bit, 16 MHz |
| Memory | 520 KB SRAM class, up to 4 MB flash | 2 KB SRAM, 32 KB flash |
| Connectivity | **Wi-Fi + Bluetooth built in** | None (needs add-on modules) |
| Price range | ₱200 – ₱500 | ₱800 – ₱1,200 |

| | Separate single-parameter sensors | **RS485 5-in-1 sensor** ✅ |
|---|---|---|
| Install | Multiple insertion points | **One** insertion point |
| Data | Multiple sources to integrate | **One** unified stream |
| Maintenance | Higher | **Lower** |
| Trade-off | Redundant if one fails | Single point of failure |

### Cost per unit

| Item | Amount |
|---|---:|
| Components (sensor ₱2,600 + other parts) | ₱4,210.00 |
| Transportation + labor | ₱1,870.00 |
| **Production cost** | **₱6,080.00** |
| Profit at 20% target margin | ₱1,216.00 |
| **Selling price** | **₱7,296.00** |

Full breakdown: [`data/cost_breakdown.csv`](data/cost_breakdown.csv)

---

## 📱 The E-Tusok App

**E-Tusok** is the Android companion app. It connects to the ESP32 over Bluetooth, shows live readings,
recommends crops and keeps a history of past predictions.

<div align="center">

| Navigation | Home | Live sensor data | Planting strategy |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/01-navigation-drawer.png" width="190"/> | <img src="assets/screenshots/02-home.png" width="190"/> | <img src="assets/screenshots/05-sensor-data-predict.png" width="190"/> | <img src="assets/screenshots/06-planting-strategy.png" width="190"/> |

| Prediction history | User manual | About | Bluetooth prompt |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/07-history.png" width="190"/> | <img src="assets/screenshots/03-user-manual-1.png" width="190"/> | <img src="assets/screenshots/08-about.png" width="190"/> | <img src="assets/screenshots/09-enable-bluetooth.png" width="190"/> |

</div>

### Using the system

**1 — Sensor unit**
1. Connect the device to a power bank (or any power source) with a **micro-USB** cable.
2. Check that the **LED on the microcontroller is blinking**.
3. Push the **5-pin sensor** into the soil.
4. The device is now ready to send readings.

**2 — Mobile app**
1. Turn on **Bluetooth** and make sure it is **paired with the device**.
2. Open E-Tusok. On first launch, **accept the requested permissions**.
3. Tap the ☰ menu → **Soil Analysis** to see live readings.
4. Tap **Predict**. Crop suggestions appear; tap **Planting Strategy** to see how to grow the selected crop.
5. Every successful prediction is saved. Open ☰ → **History** → **View Details** to review it.

> ⚠️ If the data is incomplete or invalid, no crops are suggested and an error message is shown instead.
> Check the sensor connection and re-collect.

<details>
<summary><b>What happens when readings are incomplete?</b></summary>
<br/>
<div align="center">
<img src="assets/screenshots/10-no-suggestion.png" width="260" alt="No crop suggestion shown for incomplete data"/>
</div>
</details>

---

## 🌽 Crop Recommendation

The app matches sensor readings against crop requirement profiles. Profiles for the crops analysed in the study:

| Crop | Ideal soil | Moisture | Temp (°C) | EC | N (ppm) | P (ppm) | K (ppm) |
|---|---|---|---|---|---|---|---|
| 🫑 Bell Pepper | Loamy | Moderate | 25–30 | Low | 35–50 | 10–30 | 100–150 |
| 🥕 Carrot | Loamy | Moderate | 15–22 | Low | 25–40 | 20–40 | 50–100 |
| 🍅 Tomato | Loamy | High | 20–30 | Moderate | 50–70 | 20–40 | 150–200 |
| 🌶️ Green Chili | Loamy | Low | 22–30 | Moderate | 40–60 | 10–30 | 150–250 |
| 🥬 Lettuce | Clay loam | High | 10–20 | Low | 40–60 | 20–50 | 80–120 |
| 🥬 Mustard Greens | Clay loam | Moderate | 15–22 | Moderate | 40–70 | 20–50 | 100–150 |
| 🥬 Pechay | Clay loam | High | 15–22 | Low | 40–60 | 20–40 | 100–150 |

Bell pepper also lists an ideal **pH of 6.0–6.8**. The machine-readable version is in
[`data/crop_requirements.csv`](data/crop_requirements.csv); soil-type reference tables for the Philippines and
Marinduque are in [`data/`](data/).

---

## 📊 Results

### User acceptance testing

Tested by **15 users**, including farmers at AGREA Farm.

<div align="center">

| 🏆 Rated overall experience **excellent** | ♿ Rated accessibility **excellent** | 🚫 Error-handling guidance | 💬 Clarity of information |
|:---:|:---:|:---:|:---:|
| **56%** | **84%** | **100%** agreed the system clearly communicated issues | **100%** rated it *very good* or better |

</div>

Users also asked for improvements in **instruction clarity**, **soil-parameter detection usability** and
**app interface design** — see [Limitations & Future Work](#-limitations--future-work).
Full analysis: [`docs/testing-and-results.md`](docs/testing-and-results.md).

### AgreaTech vs. the traditional soil test kit

| Feature | 🌱 AgreaTech | 🧪 Traditional test kit |
|---|---|---|
| Data collection | Automated via RS485 5-in-1 sensor | Manual, pen and paper |
| Storage | Digital, in the app | Paper records |
| Speed | Real-time analysis and suggestions | Slow; hours to days |
| Accuracy | Real-time sensor data | Prone to human error |
| Usability | Mobile app, no expertise needed | Needs trained interpretation |
| Long-term tracking | Historical data and trends | Hard to track |
| Cost | Higher up front, cheaper in the long run | Cheap up front, costly in labor |

### Feasibility

| Aspect | Verdict | Highlights |
|---|---|---|
| 🛠️ **Technical** | Feasible | Modern sensor + ESP32 give accurate, timely data; app is usable by non-technical users. *Watch:* upfront cost, training, Bluetooth range |
| 👩‍🌾 **Operational** | Feasible | Automates readings, saves labor, gives immediate feedback. *Watch:* Bluetooth interference / range |
| 💰 **Economic** | Feasible | ₱7,296 unit price with a 20% margin; competitive with the ₱5,000–₱15,000 market range |

---

## 🗂️ Repository Structure

```text
agreatech/
├── 📄 README.md
├── 📄 LICENSE
├── 📄 CITATION.cff
├── 📁 app/                 # E-Tusok Android app (source goes here)
├── 📁 firmware/            # ESP32 firmware (source goes here)
├── 📁 data/                # Crop profiles, soil-type tables, survey & cost data (CSV)
├── 📁 docs/                # Manuscript (PDF) and detailed documentation
│   ├── AgreaTech-Manuscript.pdf
│   ├── requirements.md
│   ├── testing-and-results.md
│   └── project-management.md
└── 📁 assets/              # Banner, diagrams, app screenshots, field photos
```

---

## 🚀 Getting Started

### What you need

- ESP32 DevKitC board
- RS485 5-in-1 soil sensor + RS485-to-TTL module
- Power switch and a USB power bank (or 3.7 V battery)
- An **Android** phone with Bluetooth

### Build the device

1. Wire the sensor, TTL module, switch and power to the ESP32 as shown in the [schematic](#schematic).
2. Flash the ESP32 firmware from [`firmware/`](firmware/).
3. Install the E-Tusok app from [`app/`](app/) on your phone.
4. Pair the phone with the ESP32 over Bluetooth, then follow [Using the system](#using-the-system).

> 📌 Build and flashing details are kept next to the code: see [`firmware/README.md`](firmware/README.md)
> and [`app/README.md`](app/README.md).

---

## 🔭 Limitations & Future Work

**Known limitations** (from testing and feasibility analysis)

- Bluetooth range and interference can interrupt data transmission on larger farms.
- Upfront cost may be a barrier for small-scale farmers.
- Users asked for clearer instructions, a more polished app layout and smoother soil-parameter detection.
- Crop recommendations rely on predefined profiles, not a trained model.

**Recommended next steps**

1. 🤖 **Machine learning** — try Random Forest, Decision Trees or similar models on real-time soil data.
2. 📍 **Local data** — collect field data instead of relying on online datasets.
3. 🌍 **More datasets** — extend to more regions and a wider variety of crops.
4. 🎨 **Interface refinement** — improve navigation and layout from user feedback.
5. 🛟 **Better error handling** — clearer troubleshooting guidance.

---

## 📚 Documentation

| Document | Contents |
|---|---|
| [`docs/AgreaTech-Manuscript.pdf`](docs/AgreaTech-Manuscript.pdf) | The complete capstone manuscript (Chapters 1–5 and appendices) |
| [`docs/requirements.md`](docs/requirements.md) | Functional and non-functional requirements |
| [`docs/testing-and-results.md`](docs/testing-and-results.md) | User acceptance and software evaluation results |
| [`docs/project-management.md`](docs/project-management.md) | Work breakdown structure and Gantt chart |
| [`data/README.md`](data/README.md) | Reference datasets |

---

## 👥 The Team

**Bachelor of Science in Information Technology** · College of Information and Computing Sciences ·
**Marinduque State University** · AY 2024–2025

| Developers |
|---|
| **Shierlene M. Lasic** |
| **Earlwin Kiale M. Rabi** |
| **Krizhia Ann M. Logatoc** |

| Role | Name |
|---|---|
| Capstone Adviser | Mr. Vili Dane Go |
| Co-Adviser | Mr. Wilmer Pascual |
| Review Committee Chair | Mr. Jeffrey Marapia |
| Panel Members | Mr. Melo Alojado · Mr. Jayvi Mandalihan |

### 🙏 Acknowledgements

Thank you to the **AGREA Farm family** for their cooperation and assistance, to our advisers and review panel for
their guidance, to our families and friends, and to Reuther for his continuous support.

<div align="center">

| | |
|:---:|:---:|
| <img src="assets/field/data-gathering-1.png" height="220" alt="Data gathering at AGREA Farm"/> | <img src="assets/field/data-gathering-2.png" height="220" alt="Interviews with farmers"/> |

<sub>Data gathering and interviews at AGREA Farm, Cawit, Boac, Marinduque</sub>

</div>

---

## 📄 License & Citation

Released under the [MIT License](LICENSE).

If you use this work, please cite:

```bibtex
@misc{agreatech2025,
  title  = {AgreaTech: Development of a Soil Analysis System for Intelligent Crop Recommendation},
  author = {Lasic, Shierlene M. and Rabi, Earlwin Kiale M. and Logatoc, Krizhia Ann M.},
  school = {Marinduque State University},
  year   = {2025},
  note   = {Bachelor of Science in Information Technology capstone project}
}
```

<div align="center">

**🌱 Made with care for AGREA Farm and the farmers of Marinduque 🌱**

</div>
