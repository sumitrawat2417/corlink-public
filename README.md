<div align="center">

<img src="favicon.svg" alt="CorLink logo" width="96">

# CorLink

**Web Bluetooth companion application and multimodal AI interface for the Cortex S3 AI smartwatch.**

[![Platform](https://img.shields.io/badge/Platform-Web_Bluetooth_BLE_5.0-3b82f6.svg)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)
[![Hardware Target](https://img.shields.io/badge/Hardware-Seeed_XIAO_ESP32--S3_Sense-f97316.svg)](https://www.seeedstudio.com/XIAO-ESP32S3-Sense-p-5639.html)
[![Interface](https://img.shields.io/badge/Console-PWA_Hardware_Companion-5e52fc.svg)](https://sumitrawat2417.github.io/corlink-public/)
[![License](https://img.shields.io/badge/License-Proprietary_&_Confidential-dc2626.svg)](LICENSE)

**[Launch Live App](https://sumitrawat2417.github.io/corlink-public/)** Â· [Report a Bug](https://github.com/sumitrawat2417/corlink/issues) Â· [Request a Feature](https://github.com/sumitrawat2417/corlink/issues)

</div>

---

## Overview

**CorLink** is a progressive web companion application designed for the **Cortex S3 AI** autonomous smartwatch (built on the Seeed Studio XIAO ESP32-S3 Sense platform). It provides an on-device control surface, spatial telemetry monitor, and edge AI routing hub that connects directly to the wearable hardware over low-latency Web Bluetooth (BLE 5.0).

**The problem:** Smartwatch companion ecosystems traditionally require heavy native operating system wrappers, vendor lock-in, and centralized cloud servers that harvest sensitive voice recordings, camera frames, and personal credentials.

**The approach:** CorLink operates entirely client-side in standard Chromium-based browsers without an intermediate backend server. Voice transcriptions, vision inference requests, encrypted password credentials, alarms, and QR cards are processed in memory and persisted directly to on-device browser storage (`localStorage`), giving users complete data ownership and offline resilience.

---

## System Architecture

<div align="center">

<img src="img/system-architecture.png" alt="CorLink System Architecture and Data Flow" width="820" />

</div>

<details>
<summary>View Interactive Mermaid Topology</summary>

```mermaid
flowchart TD
    subgraph WearableHardware["Cortex S3 AI Hardware Stack (Seeed XIAO ESP32-S3 Sense)"]
        direction TB
        MCU["ESP32-S3FN8 Dual-Core 240MHz + 8MB PSRAM"]
        ST7789["1.3-inch ST7789 IPS LCD (240x240 SPI)"]
        OV2640["OV2640 DVP Camera (VGA JPEG)"]
        PDM["PDM Digital Microphone (8kHz/16kHz PCM)"]
        MPU["MPU6050 6-Axis IMU (I2C 0x68)"]
        HAPTIC["ERM Vibration Motor + 2.7kHz Piezo"]
        NVS["AES-128 Encrypted Hardware NVS"]

        MCU --- ST7789
        MCU --- OV2640
        MCU --- PDM
        MCU --- MPU
        MCU --- HAPTIC
        MCU --- NVS
    end

    subgraph BLELayer["Wireless Transport (Web Bluetooth BLE 5.0)"]
        direction TB
        GATT_IAS["Immediate Alert (IAS 0x1802)"]
        GATT_AUDIO["Audio Stream (GATT 0xFF10)"]
        GATT_CAM["Camera Frame Stream (GATT 0xFF20)"]
        GATT_IMU["6-Axis Attitude Stream (GATT 0xFF00)"]
        GATT_CTRL["Display, Smart Home & RTC Sync (GATT 0xFF30)"]
    end

    subgraph CompanionApp["CorLink Companion Console (Client-Side PWA v1.1.0)"]
        direction TB
        CORE["React 19 / Vite 8 Core Runtime"]
        TWIN["3D Digital Twin Visualizer (MPU6050 Attitude)"]
        VAULT_MGR["Hardware Password Vault (4-Digit PIN)"]
        DISPLAY_MGR["ST7789 PWM, Theme & Pikachu Companion"]
        FIND_MGR["Bidirectional Find Watch / Phone Locator"]
        SMARTHOME_MGR["Interactive Smart Home Cutaway Model"]
        WEATHER_MGR["Live Weather & Battery Saver Sync"]
        HEALTH_MGR["Health Reminders (Hydration, Meals, Meds)"]
        QR_MGR["Dynamic SVG QR Code Suite"]
        ALARM_MGR["Wrist Alarms & RTC Synchronization"]
        AI_ROUTER["Multimodal AI Router (Voice, Vision, Summarizer)"]
        STORAGE["Client-Side Local Storage (100% On-Device)"]

        CORE --- TWIN
        CORE --- VAULT_MGR
        CORE --- DISPLAY_MGR
        CORE --- FIND_MGR
        CORE --- SMARTHOME_MGR
        CORE --- WEATHER_MGR
        CORE --- HEALTH_MGR
        CORE --- QR_MGR
        CORE --- ALARM_MGR
        CORE --- AI_ROUTER
        CORE --- STORAGE
    end

    subgraph CloudEdge["AI Inference Endpoints"]
        direction TB
        LLM["Groq Llama 3.3 70B Versatile"]
        STT["Groq Whisper Large V3 Turbo"]
        VISION["Vision Reasoning Models"]
    end

    WearableHardware <===> BLELayer
    BLELayer <===> CompanionApp
    AI_ROUTER <===> CloudEdge
```

</details>

---

## Interface Gallery & Visual Overview

| Wearable Hub Dashboard | Spatial Radar HUD & Proximity |
| :---: | :---: |
| <img src="img/dashboard-overview.png" alt="Wearable Hub Dashboard" width="380" /> | <img src="img/spatial-radar-hud.png" alt="Spatial Radar HUD" width="380" /> |
| *Real-time telemetry, battery monitor, clock capsule, and quick actions* | *Precision SVG radar scope with RSSI path-loss distance & IMU compass heading* |

| 3D Watch Digital Twin | ST7789 Display & Watchface Customizer |
| :---: | :---: |
| <img src="img/3d-digital-twin.png" alt="3D Watch Digital Twin" width="380" /> | <img src="img/st7789-display-customizer.png" alt="ST7789 Display Customizer" width="380" /> |
| *Interactive 3D chassis with live MPU6050 Euler attitude streaming* | *PWM backlight duty slider (10%-100%), sleep timeout & 6 dial themes* |

| Find My Smartwatch Locator | Hardware Password Vault |
| :---: | :---: |
| <img src="img/find-my-smartwatch.png" alt="Find My Smartwatch" width="380" /> | <img src="img/hardware-password-vault.png" alt="Hardware Password Vault" width="380" /> |
| *IAS 0x1802 High Alert, 2.7kHz piezo buzzer, ERM haptic & sonar audio pings* | *4-digit master PIN, starter dummy credential, CRUD, generator & NVS sync* |

| Wrist Alarms & Chimes Suite | Wrist QR Code Manager |
| :---: | :---: |
| <img src="img/wrist-alarms-suite.png" alt="Wrist Alarms Suite" width="380" /> | <img src="img/qr-code-manager.png" alt="Wrist QR Code Manager" width="380" /> |
| *FreeRTOS RTC alarm scheduling, multi-day repeating & vibration intensity* | *Dynamic vector SVG QR generation for UPI, Wi-Fi keys, and web URLs* |

| Multimodal AI Voice Assistant | Look & Ask Vision Pipeline |
| :---: | :---: |
| <img src="img/multimodal-ai-voice.png" alt="AI Voice Assistant" width="380" /> | <img src="img/multimodal-ai-vision.png" alt="Look & Ask Vision Pipeline" width="380" /> |
| *16 kHz PCM stream relay, Groq Whisper STT, Llama-3.3-70B reasoning & watch reply* | *OV2640 VGA frame capture, visual circuit board inspection & reports* |

| Smart Home & Watchface Companion | User Profile & Diagnostics Console |
| :---: | :---: |
| <img src="img/smart-home-companion.png" alt="Smart Home Automation & Pikachu Watchface Companion" width="380" /> | <img src="img/profile-diagnostics.png" alt="Profile & Diagnostics Console" width="380" /> |
| *Interactive cutaway Smart Home controls & Pikachu Pokeball companion* | *Identity management, 12H/24H format, 6 storage counters & v1.1.0 diagnostics* |

---

## Features

### 1. Multimodal AI Studio
- **Voice Assistant Stream Relay:** Decouples 16 kHz 16-bit PCM chunked audio streamed from the watch microphone, applies client-side PDM DC-offset removal and adaptive peak gain normalization (`pcmToWavBlob`), transcribes via Whisper V3 Turbo (`en`, `temperature=0`), queries Llama-3.3-70B (with live Groq `/v1/models` fallback discovery), logs conversation history locally, and transmits formatted text responses back to the watch ST7789 screen.
- **Look & Ask Vision Pipeline:** Captures snapshots from the onboard OV2640 camera, renders the JPEG stream on-screen with hardware telemetry, dispatches visual reasoning prompts, and relays analytical reports back to the wrist.
- **Long-Form Meeting AI Summarizer:** Enables unlimited recording duration through 8 kHz double-buffer threshold packet streaming (128 KB chunks) sent over BLE while recording continues on Core 1, combined in CorLink for Whisper transcription, structured executive summaries, action items, and watch display push.
- **Local Conversation History:** Retains past question-and-answer exchanges, vision analyses, and meeting summaries locally with latency metrics (Whisper ms, Llama ms) and token counts, with full copy and purge controls.

### 2. Interactive Smart Home Cutaway Control
- **Architectural Cutaway SVG Model:** Renders an interactive cutaway house visualizer directly on the Home dashboard and in an expanded full-screen control modal.
- **4 Controllable Smart Appliances:** Toggle Living Light (`living_light`), Ceiling Fan (`ceiling_fan`, with live animated rotation), Bedroom Light (`bedroom_light`), and Smart AC (`smart_ac`) with real-time glowing room lighting and wattage indicators.
- **Bidirectional Watch Sync & Live Alerts:** Control appliances from either the CorLink app (`SH <device_key> <0|1>`) or directly from the **Smart Home** app on the watch (`HOME <device_key> <0|1>`), triggering instant animated live notification popups inside CorLink.

### 3. Watchface Companion (Pikachu & Pokeball), Weather & Battery Saver
- **Interactive Pikachu & Pokeball Companion:** Official sprite visualizer on the Device tab with single-button contextual capture/release (`PK 1` / `PK 0`) synchronized directly to the watchface companion animation.
- **Live Weather & Temperature Sync:** Resolves local weather via Browser Geolocation / IP fallback and Open-Meteo API, displaying ambient conditions in the Wearable Hub card and automatically pushing `WT <tempC> <iconCode>` on connect, every minute, and on Sync Time.
- **Battery Saver Mode:** One-tap Battery Saver sync (`BS <0|1>`) that dims the ST7789 display and automatically tucks Pikachu inside the Pokeball to conserve battery.

### 4. 3D Watch Digital Twin & Spatial Attitude
- **Real-Time Attitude Visualizer:** Maps real-time MPU6050 6-axis gyroscope and accelerometer data to an interactive 3D watch model with realistic chassis and silicone strap geometry.
- **Attitude Simulation & Manual Manipulation:** Switch between automatic sinusoidal floating simulation and manual 3D drag rotation with preset perspective shortcuts (Wrist View, Screen Flat, Camera Top, Side Crown).
- **Physical Display Mirroring:** Dynamically reflects active watchface themes, crosshairs, visualizer animations, and live PWM screen brightness on the 3D twin.

### 5. Hardware Password Vault & 4-Digit Wrist PIN
- **Hardware PIN Lock Screen:** Decrypts vault entries through an interactive numeric keypad (1-9, 0, Clear, Backspace) verifying against the watch master PIN (default `7429`) with auto-submit and shake feedback.
- **Credential Management:** Full add, edit, delete, and copy workflow for accounts and masked passwords across categories (Developer, Finance, Servers, Personal).
- **Secure Password Generator:** Generates 16-character high-entropy random passwords on demand.
- **On-Wrist Relay, NVS Sync & BLE HID Typing:** Push individual credentials directly to the ST7789 display (`VL`), synchronize the entire catalog to the ESP32-S3 `cortex_vault` NVS partition (`VC`, `VA`, `VS`), update the master PIN (`VP`), and trigger BLE HID keyboard auto-typing directly from the watch.

### 6. ST7789 Display & Watchface Customizer
- **PWM Backlight Duty Control:** Continuous slider from 10% to 100% duty cycle (`PWM: 26/255` to `255/255`) with 4 presets (25% Dim, 50% Eco, 80% Normal, 100% Max).
- **Screen Sleep Timeout:** Segmented hardware timer control (15s, 30s, 60s, Always-On) managing backlight shutdown on GPIO 7 to preserve the 350mAh LiPo cell.
- **6 Dial Theme Profiles (`WP 10-15`):** Choose between Nebula Purple, Stealth Dark, Emerald Terminal, Cyber Amber, Crimson Core, and Arctic Ice with instant real-time synchronization on the 3D twin and live watchface preview frame.
- **BLE Hardware Push:** Dedicated sequential GATT transmission pushing display brightness (`BR`), timeout (`TO`), and wallpaper index (`WP`) to the ST7789 controller.

### 7. Bidirectional Find My Smartwatch & Find My Phone
- **Find My Smartwatch (`FW` & IAS `0x1802`):** Concentric sonar radar UI with live RSSI proximity readout, dual-frequency Web Audio API chimes (1760 Hz to 880 Hz), 2.7 kHz piezo buzzer, ERM haptic vibration, 5 Hz backlight strobe, and 30-second auto-cutoff.
- **Find My Phone (`FIND_PHONE` / `FIND_PHONE_STOP`):** Allows the watch to trigger an audible sonar alert and full-screen dismissible locator notification banner on the connected CorLink host device.

### 8. Health Reminders Suite (Hydration, Meals & Medication)
- **Hydration Intervals (`HW`):** Select across 8 watch intervals (`Off`, `10s Test`, `30m`, `45m`, `60m`, `90m`, `2h`, `3h`) with immediate watch timer reset.
- **Meal & Medication Scheduling (`HM`, `HD`):** Configure 4 daily meal slots and up to 5 medication reminders with custom names, times, enable toggles, and sequential bulk sync (`HC`, `HS`) into watch NVS.

### 9. Dynamic On-Wrist QR Code Suite
- **QR Code Manager:** Create, edit, and delete URL, GitHub, Wi-Fi, and payment QR records categorized under Developer, Social, Payment, and Network.
- **SVG Generation:** Generates vector QR graphics in real time via `qrcode.react` with payload verification.
- **Wrist Synchronization:** Transmits structured QR matrices into watch display RAM and NVS (`QR`, `QD`, `QC`, `QA`, `QS`) for instant wrist scanning.

### 10. Wrist Alarms & Clock Suite
- **FreeRTOS RTC Synchronization:** Configures alarms with time selectors, 7-bit repeat day bitmasks, single-slot push (`AL`), and bulk queue synchronization (`AC`, `AA`, `AS`) directly to watch hardware storage.
- **Inline 12H/24H Capsule Switcher:** Instant tap-to-switch clock formatting between 12-hour (AM/PM) and 24-hour military notation across the hero card, 3D twin, and watchface.

### 11. Spatial Radar HUD & Proximity Scanner
- **Precision SVG Vector Scope:** Viewport coordinate system (`viewBox="0 0 260 260"`) with 4 calibrated distance rings ($23\text{px}, 46\text{px}, 69\text{px}, 92\text{px}$) and continuous 360-degree rotating sweep beam.
- **Log-Distance Path-Loss Model:** Computes target distance $d = 10^{(\text{TxPower} - \text{RSSI}) / (10 \times n)}$ with $\text{TxPower} = -59\text{ dBm}$ and indoor exponent $n = 2.2$.
- **Inertial Bearing Lock:** Fuses MPU6050 yaw angle with host device orientation, providing live heading alignment and cardinal indicators (`N 0Â°`, `E 90Â°`, `S 180Â°`, `W 270Â°`).
- **Multimode Views & Scalability:** Switch between Polar Radar HUD and Cartesian Room Map with instant scaling between 2m, 5m, and 10m ranges.
- **Tactical Actions:** Immediate **Ping Audio & Haptic** alert dispatch and **Calibrate Zero** orientation reset.

### 12. Genuine BLE Peripheral Management & Serialized GATT Queue
- **Authentic Device Discovery:** Scans directly via Web Bluetooth GATT with zero mock or hardcoded peripherals.
- **Serialized GATT Write Queue:** Promises-chained `_enqueueGattWrite` queue in `bleClient.js` prevents concurrent `GATT operation already in progress` errors across multi-step telemetry, weather, time, and NVS sync bursts.
- **Active Connection Pill:** Displays live hardware with GATT name, active status badge, live RSSI/battery telemetry, and immediate Ring/Disconnect controls.

---

## Hardware Specifications

| Component | Model / Specification | Purpose | Interface |
| :--- | :--- | :--- | :--- |
| **System on Chip** | Seeed Studio XIAO ESP32-S3 Sense | Dual-Core Xtensa LX7 @ 240 MHz, 8MB PSRAM, 8MB Flash | USB-C / BLE 5.0 |
| **Display Panel** | 1.3-inch ST7789 IPS LCD (240x240) | Primary watchface, telemetry, and text rendering | 4-Wire SPI (40 MHz) |
| **Camera Sensor** | Omnivision OV2640 DVP | Look & Ask visual intelligence input (VGA 640x480) | DVP Parallel Interface |
| **Microphone** | Knowles PDM Digital Microphone | Voice assistant audio stream capture (16 kHz PCM) | PDM Interface |
| **Motion Sensor** | TDK InvenSense MPU6050 | 6-axis gyroscope and accelerometer tracking | I2C (`0x68`) |
| **Acoustic Buzzer** | Miniature Piezo Buzzer (2.7 kHz) | Find watch chime and alarm alerts | GPIO 4 (LEDC PWM) |
| **Haptic Actuator** | ERM Micro Vibration Motor (3V) | Silent wrist alarms and notification haptics | GPIO 8 (NPN Driver) |
| **Power Source** | 3.7V 350mAh Lithium Polymer Cell | Internal wearable battery pack | DW01 Protection Circuit |

### Pin Assignments

Pin numbering corresponds to ESP32-S3 GPIO designations:

| Peripheral | Peripheral Pin | ESP32-S3 GPIO | Function |
| :--- | :--- | :--- | :--- |
| **ST7789 LCD** | SCL / SCK | GPIO 21 | SPI Clock |
| **ST7789 LCD** | SDA / MOSI | GPIO 47 | SPI Master Out |
| **ST7789 LCD** | RES / RESET | GPIO 44 | Hardware Reset |
| **ST7789 LCD** | DC | GPIO 43 | Data / Command Select |
| **ST7789 LCD** | BLK / Backlight | GPIO 7 | PWM Backlight Dimming |
| **MPU6050 IMU** | SDA | GPIO 5 | I2C Data Line |
| **MPU6050 IMU** | SCL | GPIO 6 | I2C Clock Line |
| **Piezo Buzzer** | Positive (+) | GPIO 4 | Tone Frequency Generation |
| **Haptic Motor** | Gate / Base | GPIO 8 | Vibration Motor Control |

---

## Communication & BLE GATT Architecture

CorLink interfaces with the Cortex OS firmware through custom and standard Bluetooth Low Energy GATT services:

| Service Name | UUID | Characteristic | Purpose |
| :--- | :--- | :--- | :--- |
| **Immediate Alert (IAS)** | `0x1802` | `0x2A06` (Alert Level) | Triggers Find Watch audible chime and vibration (`0x02` High Alert) |
| **Core OS Sync & Telemetry** | `0xFF00` | `0xFF01` (Write) / `0xFF02` (Notify) | Pushes RTC (`ST`), Display (`BR`/`TO`/`WP`), Weather (`WT`), Pikachu (`PK`), Smart Home (`SH`), Health (`HW`/`HM`/`HD`), Vault, QR & Alarms; receives IMU (`TLM`), `RSSI`, `HOME`, `FIND_PHONE` |
| **Multimodal AI Stream** | `19B10000-...` | `19B10001` (Notify) / `19B10002` (Write) | Streams 16kHz/8kHz PDM PCM audio & OV2640 JPEG frames; relays chunked AI text replies (`0x20`/`0x21`/`0x22`) |
| **Audio Stream** | `0xFF10` | `0xFF11` (Notify) | Relays 16 kHz / 8 kHz 16-bit PCM voice & meeting chunks from the PDM microphone |
| **Camera Frame Stream** | `0xFF20` | `0xFF21` (Notify) | Streams sequenced JPEG buffer packets from the OV2640 sensor |
| **Display & RTC Control** | `0xFF30` | `0xFF31` (Write) | Auxiliary display PWM brightness, sleep timeout, and theme controls |
| **Encrypted NVS Vault** | `0xFF40` | `0xFF41` (Read/Write) | Synchronizes AES-128 encrypted credential blobs to flash storage |

---

## Tech Stack

| Layer | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Framework** | React | 19.3.1 | Component architecture and state management |
| **Build System** | Vite | 8.3.6 | Fast local development server and optimized rollup bundling |
| **Styling** | Tailwind CSS | 4.3.5 | Utility-first CSS framework with custom glassmorphism styling |
| **Iconography** | Lucide React | 1.77.0 | Clean vector iconography with zero emoji dependencies |
| **QR Code Engine** | qrcode.react | 4.2.0 | Client-side vector SVG QR code rendering |
| **Audio Synthesis** | Web Audio API | Native | Oscillator-driven acoustic locator sonar chirps |
| **Hardware Link** | Web Bluetooth API | Native | Direct browser-to-ESP32 BLE GATT client connection |
| **Linter** | Oxlint | 1.90.0 | High-performance JavaScript/JSX code validation |

---

## Getting Started

### Prerequisites

- **Node.js:** v20.x or v22.x LTS installed
- **Package Manager:** npm (bundled with Node.js)
- **Browser:** Google Chrome, Microsoft Edge, Brave, or Opera (Web Bluetooth API support required)
- **Host Hardware:** Bluetooth 4.2 or BLE 5.0 host adapter

### Installation & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/sumitrawat2417/corlink.git
   cd corlink
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Launch the development server:
   ```bash
   npm run dev
   ```

4. Build production assets:
   ```bash
   npm run build
   ```

### Verify It Works

Open your browser to `http://localhost:5173/`:
- The hero card displays real-time RTC clock time (`00:53`) with an active 12H/24H format capsule.
- The 3D watch visualizer renders the smartwatch chassis with dynamic attitude floating.
- Clicking **Scan Nearby** or the watch radar badge prompts the browser's native Bluetooth device picker (`navigator.bluetooth.requestDevice`).

---

## Configuration

CorLink stores all operational parameters directly on the client. No `.env` credentials are required to run the interface:

| Key | Storage Target | Description | Default |
| :--- | :--- | :--- | :--- |
| `corlink_user_profile` | `localStorage` | User display name, professional title, and watch label | `Sumit Rawat / Cortex S3 AI Developer` |
| `corlink_time_format` | `localStorage` | Active clock display format (`12h` vs `24h`) | `24h` |
| `corlink_llm_config` | `localStorage` | AI provider selection, model identifier, and private API key | Groq / `llama-3.3-70b-versatile` |
| `corlink_qr_codes_v2` | `localStorage` | Saved dynamic QR cards synced with watch NVS | App, GitHub & Cortex S3 Cards |
| `corlink_alarms_v2` | `localStorage` | Scheduled wrist alarms, active days, and vibration levels | 2 Default Alarms |
| `corlink_health_reminders_v1` | `localStorage` | Hydration interval, 4 Meal slots, and up to 5 Medications | 60m Hydration Â· 4 Meals Â· 2 Meds |
| `corlink_smart_home_v1` | `localStorage` | Smart Home appliance states and last watch/app event | All Off |
| `corlink_weather_v1` | `localStorage` | Cached temperature (`Â°C`), condition label, and WMO icon code | Auto-synced via Open-Meteo |
| `corlink_vault_pin` | `localStorage` | 4-digit master decryption PIN for credential storage | `7429` |
| `corlink_vault_items_v2` | `localStorage` | Hardware Vault credential records synced with NVS | 1 Starter Dummy Entry |
| `corlink_display_settings` | `localStorage` | ST7789 display brightness, sleep timeout, and active theme | `85% PWM / 30s / nebula` |
| `corlink_voice_history` | `localStorage` | Cached voice conversation exchanges and latency benchmarks | Sample Conversation Records |
| `corlink_vision_history` | `localStorage` | Cached Look & Ask visual analysis records | Sample Vision Records |
| `corlink_summary_history` | `localStorage` | Stored AI Summarizer transcriptions and executive briefs | Empty Array `[]` |

---

## Usage Workflow

1. **Connect Smartwatch:** Tap **Scan Nearby** or the circular watch badge on the hero card. Select your `Cortex S3 AI` peripheral from the Bluetooth pairing dialog. Time, weather, and camera rotation sync automatically over GATT.
2. **Control Smart Home & Companion:** Toggle lights, ceiling fan, or AC in the **Interactive Smart Home Model** (or directly from the watch's Smart Home app), and summon/tuck **Pikachu** into the Pokeball on the Device tab.
3. **Configure Display & Health Reminders:** Open **Display & Watchface** (`BR`, `TO`, `WP 10-15`) or **Health Reminders** (`HW`, `HM`, `HD`) to customize screen settings, hydration intervals, meals, and medications.
4. **Execute AI Inference & Summarization:** Enter your Groq API key in **Profile -> AI Inference Key**. Under **AI Studio**, ask voice questions, snap OV2640 photos for **Look & Ask**, or stream long 8 kHz meetings to **Recording / Summarizer**.
5. **Locate Devices & Manage Vault:** Trigger **Find Watch** (`FW` / IAS `0x1802`) or respond to watch-initiated **Find Phone** pings, and unlock the **Password Vault** (`7429`) to push or type credentials from your wrist.

---

## Project Structure

```text
corlink/
â”œâ”€â”€ docs/                            # Internal engineering specs & references (git-ignored)
â”‚   â”œâ”€â”€ 01_PROJECT_OVERVIEW.md
â”‚   â”œâ”€â”€ 02_FEATURES.md
â”‚   â”œâ”€â”€ 03_USER_GUIDE.md
â”‚   â”œâ”€â”€ 04_ARCHITECTURE_AND_PROTOCOL.md
â”‚   â””â”€â”€ 05_DEVELOPER_AND_DEPLOYMENT_GUIDE.md
â”œâ”€â”€ img/                             # Architecture diagram & application screenshots
â”‚   â””â”€â”€ system-architecture.png      # High-res System Architecture & Data Flow diagram
â”œâ”€â”€ public/                          # Static distribution assets
â”‚   â”œâ”€â”€ favicon.svg                  # CorLink primary brand vector icon
â”‚   â””â”€â”€ icons.svg                    # Peripheral sprite assets
â”œâ”€â”€ scripts/                         # Automation and synchronization tooling
â”‚   â”œâ”€â”€ create-codebase-zip.ps1      # Creates clean source-only codebase zip archive
â”‚   â””â”€â”€ sync-repos.ps1               # Dual-repository verification, build, and push pipeline
â”œâ”€â”€ src/                             # Application source code
â”‚   â”œâ”€â”€ assets/                      # Bundled companion sprite assets (Pikachu, Pokeball)
â”‚   â”œâ”€â”€ ble/
â”‚   â”‚   â””â”€â”€ bleClient.js             # Web Bluetooth GATT client & sequential write queue
â”‚   â”œâ”€â”€ utils/
â”‚   â”‚   â””â”€â”€ aiClient.js              # PDM audio conditioning, Whisper STT, Llama & Vision API
â”‚   â”œâ”€â”€ App.jsx                      # Main dashboard, Smart Home cutaway, state engines & modals
â”‚   â”œâ”€â”€ index.css                    # Tailwind CSS v4 styling, keyframe animations, typography
â”‚   â””â”€â”€ main.jsx                     # React 19 application entry point
â”œâ”€â”€ dist/                            # Compiled production distribution (deployed to public repo)
â”œâ”€â”€ index.html                       # HTML5 application shell and viewport metadata
â”œâ”€â”€ package.json                     # Dependency definitions and lifecycle scripts (v1.1.0)
â”œâ”€â”€ vite.config.js                   # Vite 8 bundling and React plugin configuration
â””â”€â”€ README.md                        # Primary repository documentation
```

---

## Deployment & Dual-Repository Architecture

CorLink utilizes a dual-repository deployment pipeline to safeguard proprietary source assets while serving the compiled client application on GitHub Pages:

- **Private Source Repository:** `https://github.com/sumitrawat2417/corlink` (Full React application source, configuration, and internal tooling)
- **Public Distribution Repository:** `https://github.com/sumitrawat2417/corlink-public` (Contains only the production `dist/` bundle)
- **Live Deployment URL:** `https://sumitrawat2417.github.io/corlink-public/`

### Synchronization Pipeline

Deployments are synchronized across both remotes using the automated PowerShell pipeline:

```bash
npm run sync
```

The script executes 5 automated stages:
1. Compiles production assets via `vite build` into `dist/`.
2. Validates that internal `docs/` directories are strictly excluded from git tracking.
3. Stages, commits, and pushes source changes to the private repository (`corlink`).
4. Generates distribution metadata.
5. Synchronizes and pushes the compiled distribution to the public repository (`corlink-public`) to trigger GitHub Pages deployment.

---

## Status and Known Limitations

- **Development Status:** Active development. Core hardware telemetry, AI streaming, password vault, alarms, display controls, and audio locator systems are verified and functional.
- **Browser Compatibility:** Web Bluetooth is fully supported in Chromium browsers (Chrome, Edge, Brave) on desktop and Android. iOS Safari does not natively support Web Bluetooth without third-party WebBLE browsers.
- **Hardware Dependency:** BLE GATT characteristics require the Cortex S3 AI firmware running on the XIAO ESP32-S3 Sense. In disconnected mode, the interface provides comprehensive digital twin simulation and preview fallbacks.
- **Audio Autoplay Restrictions:** Browser policies require user interaction before the Web Audio API can emit locator sonar pings when triggering Find Watch.

---

## License & Proprietary Notice

This software is strictly **PROPRIETARY AND CONFIDENTIAL**.

Copyright &copy; 2026 Sumit Rawat. All Rights Reserved.

Unauthorized copying, modification, distribution, reverse engineering, or commercial exploitation of this codebase or associated hardware firmware files, in whole or in part, via any medium is strictly prohibited without prior written permission from the copyright holder.

---

<div align="center">

**Designed and developed by [Forbit](https://github.com/sumitrawat2417) (Sumit Rawat)**

[GitHub](https://github.com/sumitrawat2417)

</div>
