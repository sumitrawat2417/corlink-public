<div align="center">

<img src="favicon.svg" alt="CorLink logo" width="96">

# CorLink

**Web Bluetooth companion application and multimodal AI interface for the Cortex S3 AI smartwatch.**

[![Platform](https://img.shields.io/badge/Platform-Web_Bluetooth_BLE_5.0-3b82f6.svg)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)
[![Hardware Target](https://img.shields.io/badge/Hardware-Seeed_XIAO_ESP32--S3_Sense-f97316.svg)](https://www.seeedstudio.com/XIAO-ESP32S3-Sense-p-5639.html)
[![Interface](https://img.shields.io/badge/Console-PWA_Hardware_Companion-5e52fc.svg)](https://sumitrawat2417.github.io/corlink-public/)
[![License](https://img.shields.io/badge/License-Proprietary_&_Confidential-dc2626.svg)](LICENSE)

**[Launch Live App](https://sumitrawat2417.github.io/corlink-public/)** · [Report a Bug](https://github.com/sumitrawat2417/corlink/issues) · [Request a Feature](https://github.com/sumitrawat2417/corlink/issues)

</div>

---

## Overview

**CorLink** is a progressive web companion application designed for the **Cortex S3 AI** autonomous smartwatch (built on the Seeed Studio XIAO ESP32-S3 Sense platform). It provides an on-device control surface, spatial telemetry monitor, and edge AI routing hub that connects directly to the wearable hardware over low-latency Web Bluetooth (BLE 5.0).

**The problem:** Smartwatch companion ecosystems traditionally require heavy native operating system wrappers, vendor lock-in, and centralized cloud servers that harvest sensitive voice recordings, camera frames, and personal credentials.

**The approach:** CorLink operates entirely client-side in standard Chromium-based browsers without an intermediate backend server. Voice transcriptions, vision inference requests, encrypted password credentials, alarms, and QR cards are processed in memory and persisted directly to on-device browser storage (`localStorage`), giving users complete data ownership and offline resilience.

<div align="center">

<img src="img/dashboard-overview.png" alt="CorLink Wearable Hub Dashboard" width="320" />
<br>
<em>Wearable Hub Dashboard: live BLE telemetry, battery/FPS/PSRAM monitors, clock &amp; weather sync, and Quick Access tiles</em>

</div>

---

## System Architecture

<div align="center">

<img src="img/system-architecture.png" alt="CorLink System Architecture and Data Flow" width="820" />

</div>

<details>
<summary>View Interactive Mermaid Topology</summary>

```mermaid
flowchart TD
    subgraph WearableHardware["Target Wearable (Cortex S3 AI Smartwatch)"]
        direction TB
        MCU["ESP32-S3 Dual-Core BLE 5.0 MCU"]
        ST7789["1.3-inch IPS Watchface Display"]
        OV2640["Onboard Camera Sensor"]
        PDM["Digital Microphone (8kHz/16kHz PCM)"]
        MPU["6-Axis Motion & Attitude Sensor"]
        HAPTIC["Haptic Motor & Piezo Alerts"]
        NVS["On-Device Encrypted Storage"]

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

## Features

### 1. Multimodal AI Studio
- **Voice Assistant Stream Relay:** Decouples 16 kHz 16-bit PCM chunked audio streamed from the watch microphone, applies client-side PDM DC-offset removal and adaptive peak gain normalization (`pcmToWavBlob`), transcribes via Whisper V3 Turbo (`en`, `temperature=0`), queries Llama-3.3-70B (with live Groq `/v1/models` fallback discovery), logs conversation history locally, and transmits formatted text responses back to the watch screen.
- **Look & Ask Vision Pipeline:** Captures snapshots from the onboard watch camera, renders the JPEG stream on-screen with telemetry, dispatches visual reasoning prompts, and relays analytical reports back to the wrist.
- **Long-Form Meeting AI Summarizer:** Enables unlimited recording duration through 8 kHz double-buffer threshold packet streaming (128 KB chunks) sent over BLE, combined in CorLink for Whisper transcription, structured executive summaries, action items, and watch display push.
- **Local Conversation History:** Retains past question-and-answer exchanges, vision analyses, and meeting summaries locally with latency metrics (Whisper ms, Llama ms) and token counts, with full copy and purge controls.

| Multimodal AI Voice & Summarizer | Look & Ask Vision Pipeline |
| :---: | :---: |
| <img src="img/multimodal-ai-voice.png" alt="AI Voice Assistant" width="320" /> | <img src="img/multimodal-ai-vision.png" alt="Look & Ask Vision Pipeline" width="320" /> |
| *16 kHz / 8 kHz PCM stream relay, Whisper STT, Llama reasoning & watch reply* | *Camera frame capture, visual inspection prompts & structured reports* |

### 2. Interactive Smart Home, Watchface Companion & Weather Sync
- **Architectural Cutaway Smart Home Model:** Interactive SVG cutaway house visualizer enabling live toggling of Living Light (`living_light`), Ceiling Fan (`ceiling_fan`), Bedroom Light (`bedroom_light`), and Smart AC (`smart_ac`) with bidirectional BLE sync (`SH` / `HOME`) and live popup notifications when toggled from the watch.
- **Pikachu & Pokeball Watchface Companion:** Official sprite visualizer on the Device tab with contextual capture/release (`PK 1` / `PK 0`) synchronized directly to the watchface companion animation and linked with Battery Saver (`BS`).
- **Live Weather & Temperature Sync:** Resolves local weather via Browser Geolocation / IP fallback and Open-Meteo API, displaying ambient conditions in the Wearable Hub card and automatically pushing `WT <tempC> <iconCode>` on connect, every minute, and on Sync Time.

<div align="center">

<img src="img/smart-home-companion.png" alt="Smart Home Automation & Pikachu Watchface Companion" width="320" />
<br>
<em>Interactive Smart Home cutaway controls (2/4 active appliances) &amp; Pikachu Pokeball watchface companion</em>

</div>

### 3. 3D Watch Digital Twin & Quick QR Strip
- **Real-Time Attitude Visualizer:** Maps live 6-axis gyroscope and accelerometer telemetry to an interactive 3D watch model with realistic chassis and strap geometry, alongside an integrated On-Wrist QR Codes strip right below the visualizer.
- **Attitude Simulation & Manual Manipulation:** Switch between automatic sinusoidal floating simulation and manual 3D drag rotation with preset perspective shortcuts (Wrist View, Screen Flat, Camera Top, Side Crown).
- **Physical Display Mirroring:** Dynamically reflects active watchface themes, crosshairs, visualizer animations, and screen brightness on the 3D twin.

<div align="center">

<img src="img/3d-digital-twin.png" alt="3D Watch Digital Twin & On-Wrist QR Codes" width="320" />
<br>
<em>Interactive 3D Digital Twin with live Pitch/Roll/Yaw attitude streaming &amp; synced On-Wrist QR card strip</em>

</div>

### 4. Display & Watchface Customizer
- **Backlight Brightness Control:** Continuous slider from 10% to 100% brightness with 4 presets (25% Dim, 50% Eco, 80% Normal, 100% Max).
- **Screen Sleep Timeout:** Segmented timer control (15s, 30s, 60s, Always-On) to balance readability and watch battery life.
- **6 Dial Theme Profiles (`WP 10-15`):** Choose between Nebula Purple, Stealth Dark, Emerald Terminal, Cyber Amber, Crimson Core, and Arctic Ice with instant real-time synchronization on the 3D twin and live watchface preview frame.
- **BLE Push:** Dedicated sequential GATT transmission pushing display brightness (`BR`), timeout (`TO`), and wallpaper index (`WP`) directly to the watch.

<div align="center">

<img src="img/st7789-display-customizer.png" alt="Display & Watchface Customizer" width="320" />
<br>
<em>Backlight brightness slider (10%-100%), sleep timeout controls &amp; 6 watchface dial themes</em>

</div>

### 5. Hardware Password Vault & 4-Digit Wrist PIN
- **Hardware PIN Lock Screen:** Decrypts vault entries through an interactive numeric keypad (1-9, 0, Clear, Backspace) verifying against the master PIN (default `7429`) with auto-submit and shake feedback.
- **Credential Management & Generator:** Full add, edit, delete, and copy workflow across categories with an on-demand 16-character high-entropy password generator.
- **On-Wrist Relay, NVS Sync & BLE HID Typing:** Push individual credentials directly to the watch (`VL`), synchronize the entire catalog to watch NVS (`VC`, `VA`, `VS`), update the master PIN (`VP`), and trigger BLE HID keyboard auto-typing from the watch.

<div align="center">

<img src="img/hardware-password-vault.png" alt="Hardware Password Vault" width="320" />
<br>
<em>4-digit master PIN keypad, credential CRUD, password generator &amp; watch NVS synchronization</em>

</div>

### 6. Dynamic On-Wrist QR Code Manager
- **QR Code Manager:** Create, edit, and delete URL, GitHub, Wi-Fi, and payment QR records categorized under Developer, Social, Payment, and Network.
- **Vector SVG Generation:** Generates clean vector QR graphics in real time via `qrcode.react` with instant payload verification.
- **Wrist Synchronization:** Transmits structured QR matrices into watch display memory and storage (`QR`, `QD`, `QC`, `QA`, `QS`) for instant wrist scanning.

<div align="center">

<img src="img/qr-code-manager.png" alt="Wrist QR Code Manager" width="320" />
<br>
<em>Vector SVG QR code creation and synchronization for UPI, Wi-Fi provisioning, and web links</em>

</div>

### 7. Wrist Alarms, Health Reminders & Clock Suite
- **Wrist Alarms & RTC Sync:** Configures alarms with time selectors, 7-bit repeat day bitmasks, single-slot push (`AL`), and bulk queue synchronization (`AC`, `AA`, `AS`), paired with an instant 12H/24H format switcher.
- **Health Reminders (`HW`, `HM`, `HD`):** Configure 8 hydration intervals (`Off`, `10s Test`, `30m`–`3h`), 4 daily meal slots, and up to 5 medication reminders synced sequentially (`HC`, `HS`) to the watch.

<div align="center">

<img src="img/wrist-alarms-suite.png" alt="Wrist Alarms & Chimes Suite" width="320" />
<br>
<em>Multi-day alarm scheduling, repeat day bitmasks, vibration styles &amp; real-time watch RTC sync</em>

</div>

### 8. Spatial Radar HUD & Bidirectional Find My Watch / Phone
- **Spatial Radar Scope & Room Map:** Precision SVG radar scope (`viewBox="0 0 260 260"`) with 4 distance rings, continuous 360-degree sweep beam, log-distance RSSI path-loss distance calculation, fused IMU/host compass bearing (`N 0°`, `E 90°`, `S 180°`, `W 270°`), and 2m/5m/10m scaling.
- **Bidirectional Find My Watch / Phone:** Trigger high-priority watch alerts (`FW` & IAS `0x1802`) alongside Web Audio API sonar pings, or answer watch-initiated `FIND_PHONE` alerts directly inside CorLink.

| Spatial Radar HUD & Proximity | Bidirectional Find My Watch Locator |
| :---: | :---: |
| <img src="img/spatial-radar-hud.png" alt="Spatial Radar HUD" width="320" /> | <img src="img/find-my-smartwatch.png" alt="Find My Smartwatch" width="320" /> |
| *SVG radar scope with RSSI path-loss distance &amp; IMU compass heading* | *IAS 0x1802 High Alert, concentric sonar UI &amp; Web Audio chimes* |

### 9. Genuine BLE Peripheral Management & Serialized GATT Queue
- **Authentic Device Discovery:** Scans directly via Web Bluetooth GATT with zero mock or hardcoded peripherals.
- **Serialized GATT Write Queue:** Promise-chained `_enqueueGattWrite` queue in `bleClient.js` prevents concurrent `GATT operation already in progress` errors across multi-step telemetry, weather, time, and NVS sync bursts.
- **Active Connection Pill:** Displays live hardware with GATT name, active status badge, live RSSI/battery telemetry, and immediate Ring/Disconnect controls.

---

## Compatible Wearable Hardware (Surface Overview)

CorLink is built as the client-side companion console for the **Cortex S3 AI** smartwatch (based on the Seeed Studio XIAO ESP32-S3 Sense platform). At a high level, the wearable exposes its sensors and UI state to CorLink exclusively over low-power BLE 5.0:

| Capability | Watch Component | Integration in CorLink |
| :--- | :--- | :--- |
| **Compute & Radio** | ESP32-S3 BLE 5.0 SoC | Direct browser-to-watch Web Bluetooth GATT link |
| **Display Panel** | 1.3-inch Color IPS Watchface | Remote brightness, timeout, 6 themes, weather & companion sync |
| **Camera Input** | Onboard Camera Sensor | Chunked JPEG capture for Look & Ask visual AI |
| **Microphone Input** | Digital PDM Microphone | 16 kHz voice queries & 8 kHz long-form meeting streams |
| **Motion Tracking** | 6-Axis Attitude Sensor (IMU) | Real-time 3D Digital Twin orientation & Spatial Radar bearing |
| **Locator Alerts** | Piezo Buzzer & Haptic Motor | Remote acoustic & vibration Find My Watch alerts |

*(When no physical smartwatch is paired, CorLink runs smoothly in offline Simulation mode for full UI exploration.)*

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
| `corlink_health_reminders_v1` | `localStorage` | Hydration interval, 4 Meal slots, and up to 5 Medications | 60m Hydration · 4 Meals · 2 Meds |
| `corlink_smart_home_v1` | `localStorage` | Smart Home appliance states and last watch/app event | All Off |
| `corlink_weather_v1` | `localStorage` | Cached temperature (`°C`), condition label, and WMO icon code | Auto-synced via Open-Meteo |
| `corlink_vault_pin` | `localStorage` | 4-digit master decryption PIN for credential storage | `7429` |
| `corlink_vault_items_v2` | `localStorage` | Hardware Vault credential records synced with NVS | 1 Starter Dummy Entry |
| `corlink_display_settings` | `localStorage` | ST7789 display brightness, sleep timeout, and active theme | `85% PWM / 30s / nebula` |
| `corlink_voice_history` | `localStorage` | Cached voice conversation exchanges and latency benchmarks | Sample Conversation Records |
| `corlink_vision_history` | `localStorage` | Cached Look & Ask visual analysis records | Sample Vision Records |
| `corlink_summary_history` | `localStorage` | Stored AI Summarizer transcriptions and executive briefs | Empty Array `[]` |

<div align="center">

<img src="img/profile-diagnostics.png" alt="User Profile & Diagnostics Console" width="320" />
<br>
<em>Profile management, 12H/24H clock toggle, API key settings (BYOK), 6 storage counters &amp; v1.1.0 diagnostics</em>

</div>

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
├── docs/                            # Internal engineering specs & references (git-ignored)
│   ├── 01_PROJECT_OVERVIEW.md
│   ├── 02_FEATURES.md
│   ├── 03_USER_GUIDE.md
│   ├── 04_ARCHITECTURE_AND_PROTOCOL.md
│   └── 05_DEVELOPER_AND_DEPLOYMENT_GUIDE.md
├── img/                             # Architecture diagram & application screenshots
│   └── system-architecture.png      # High-res System Architecture & Data Flow diagram
├── public/                          # Static distribution assets
│   ├── favicon.svg                  # CorLink primary brand vector icon
│   └── icons.svg                    # Peripheral sprite assets
├── scripts/                         # Automation and synchronization tooling
│   ├── create-codebase-zip.ps1      # Creates clean source-only codebase zip archive
│   └── sync-repos.ps1               # Dual-repository verification, build, and push pipeline
├── src/                             # Application source code
│   ├── assets/                      # Bundled companion sprite assets (Pikachu, Pokeball)
│   ├── ble/
│   │   └── bleClient.js             # Web Bluetooth GATT client & sequential write queue
│   ├── utils/
│   │   └── aiClient.js              # PDM audio conditioning, Whisper STT, Llama & Vision API
│   ├── App.jsx                      # Main dashboard, Smart Home cutaway, state engines & modals
│   ├── index.css                    # Tailwind CSS v4 styling, keyframe animations, typography
│   └── main.jsx                     # React 19 application entry point
├── dist/                            # Compiled production distribution (deployed to public repo)
├── index.html                       # HTML5 application shell and viewport metadata
├── package.json                     # Dependency definitions and lifecycle scripts (v1.1.0)
├── vite.config.js                   # Vite 8 bundling and React plugin configuration
└── README.md                        # Primary repository documentation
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
