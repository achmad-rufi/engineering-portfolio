# Engineering & Creative Technology Portfolio — Achmad Rufi

Kumpulan dokumentasi proyek teknik elektro, *embedded systems* / IoT, otomasi industri (PLC & *computer vision*), aplikasi web & AI lokal, serta *creative tooling* (ekstensi Adobe Premiere Pro & Illustrator).

> Dokumentasi ini disusun berdasarkan catatan pengembangan proyek lintas sesi yang terverifikasi, sebagai indeks portofolio terpusat untuk menampilkan arsitektur sistem, *tech stack*, keputusan teknis, dan status implementasi tiap karya.

---

## Peta Bidang & Teknologi

```mermaid
flowchart LR
    P["Engineering Portfolio"] --> IOT["IoT & Embedded Systems"]
    P --> AUTO["Industrial Automation & CV"]
    P --> WEB["Web, Digital Twin & Local AI"]
    P --> CREATIVE["Adobe CEP Tooling & Media"]

    IOT --> IOT1["ESP32 / ESP32-S3 / ESP32-C3 / STM32"]
    IOT --> IOT2["LoRa SX1262 / nRF24L01+ / SIM800L"]
    AUTO --> AUTO1["Mitsubishi FX5U PLC / Sensor JAVS18-1022K"]
    AUTO --> AUTO2["Python / OpenCV / YOLO"]
    WEB --> WEB1["Flask / FastAPI / SQLite / Ollama"]
    CREATIVE --> CREATIVE1["Adobe CEP / Node.js / ExtendScript / MCP"]
```

---

## Daftar Proyek Terdokumentasi

### 1. IoT, Embedded Systems, RF & Power Electronics
| # | Proyek | Teknologi Utama | Repo Kode / Status | Dokumentasi |
|---|---|---|---|---|
| 01 | **IoT Railway Monitoring (LoRa)** | ESP32-S3, Heltec HTIT-TX, LoRa, MicroSD, HMAC Binary Protocol | [GitHub Repo](https://github.com/achmad-rufi/IoT_Railway_Monitoring) · Prototipe & PRD | [01-iot-railway-monitoring-lora.md](docs/projects/01-iot-railway-monitoring-lora.md) |
| 02 | **RC Boat Wireless TX/RX** | ESP32, ESP32-C3, nRF24L01, ESC, Dual Servo, Failsafe | [GitHub Repo](https://github.com/achmad-rufi/RC_Boat_TX_RX) · Kode TX/RX | [02-rc-boat-wireless-tx-rx.md](docs/projects/02-rc-boat-wireless-tx-rx.md) |
| 03 | **Universal Multi-Vehicle RC Remote** | ESP32, ESP32-C3 / Arduino Nano, nRF24L01+ PA/LNA, OLED 0.96", MINI560 | Desain Arsitektur & PRD | [03-universal-rc-remote-nrf24.md](docs/projects/03-universal-rc-remote-nrf24.md) |
| 04 | **Custom 30A Brushless ESC** | STM32, MOSFET 3-Phase Bridge, IR2101/DRV8302, Back-EMF, Pico Scope | Rancangan Hardware & Firmware | [04-custom-30a-brushless-esc.md](docs/projects/04-custom-30a-brushless-esc.md) |
| 05 | **Diagnostik & Perbaikan Heltec LoRa V1.2** | Heltec Wireless Tracker V1.2 (SX1262), Analisis Short Rail 3.3V, ESP32-S3 | Diagnostik & Rencana Uji | [05-heltec-lora-tracker-repair.md](docs/projects/05-heltec-lora-tracker-repair.md) |
| 06 | **Akuisisi Sensor Strain Gauge ESP32-S3** | Y3 Strain Gauge Amp, BF350-3AA, Voltage Divider, ESP32-S3 ADC | [GitHub Repo](https://github.com/achmad-rufi/IoT_Railway_Monitoring) · Uji Kalibrasi | [06-strain-gauge-esp32-s3.md](docs/projects/06-strain-gauge-esp32-s3.md) |
| 07 | **IoT Portable pH & Water Monitor (KKN)** | ESP32, Sensor pH, Ultrasonik, SIM800L GSM, LCD I2C, Relay 2-Ch | [GitHub Repo](https://github.com/achmad-rufi/Portable-tool-for-measuring-pH-and-IOT-in-fish-ponds) · Sistem Lapangan | [07-kkn-iot-ph-water-monitor.md](docs/projects/07-kkn-iot-ph-water-monitor.md) |

### 2. Otomasi Industri, PLC & Computer Vision
| # | Proyek | Teknologi Utama | Status | Dokumentasi |
|---|---|---|---|---|
| 08 | **Perlintasan Kereta Api Otomatis (ITERA × PT KAI)** | Mitsubishi FX5U PLC, 4× Sensor JAVS18-1022K, Motor HOULE 180W, Intel NUC, YOLO | [PAKSA Simulator](https://github.com/achmad-rufi/PAKSA) · Pra-DED & Prototipe | [08-railway-level-crossing-plc-vision.md](docs/projects/08-railway-level-crossing-plc-vision.md) |
| 09 | **Penghitung Bibit Ikan Otomatis** | Python, OpenCV (Thresholding, Morphology, Contours, Bounding Box) | Proyek Pengolahan Citra Digital | [09-fish-fry-counter-opencv.md](docs/projects/09-fish-fry-counter-opencv.md) |

### 3. Aplikasi Web, Digital Twin & AI Lokal
| # | Proyek | Teknologi Utama | Status | Dokumentasi |
|---|---|---|---|---|
| 10 | **Digital Twin Dashboard PLTS Off-Grid** | Python Flask, SQLite, HTML/CSS, Pandas, OpenPyXL | Dashboard Simulasi Web | [10-plts-offgrid-digital-twin.md](docs/projects/10-plts-offgrid-digital-twin.md) |
| 11 | **AI Asisten Pribadi Lokal** | Python FastAPI, Uvicorn, Ollama (Tahap 2) | Server Lokal Tahap 1 | [11-local-ai-assistant-fastapi.md](docs/projects/11-local-ai-assistant-fastapi.md) |

### 4. Creative Tooling & Pipeline Produksi Media
| # | Proyek | Teknologi Utama | Status | Dokumentasi |
|---|---|---|---|---|
| 12 | **Danceine AI Bridge (Premiere Pro CEP)** | Adobe CEP 12, Node.js HTTP Bridge, ExtendScript JSX, Python, MCP, `.mogrt`/`.prfpset` | Terpasang & Aktif di Lokal | [12-danceine-premiere-cep-bridge.md](docs/projects/12-danceine-premiere-cep-bridge.md) |
| 13 | **Antigravity Illustrator Bridge (Illustrator CEP)** | Adobe CEP 9, Node.js HTTP Bridge, ExtendScript JSX, MCP, Vector Layering | Terpasang & Aktif di Lokal | [13-antigravity-illustrator-cep-bridge.md](docs/projects/13-antigravity-illustrator-cep-bridge.md) |
| 14 | **Pipeline Aset Video Short 9:16** | Ilustrasi Karakter PNG Transparan, Latar Laboratorium Terpisah, Premiere Pro | Alur Produksi Konten | [14-faceless-shorts-asset-pipeline.md](docs/projects/14-faceless-shorts-asset-pipeline.md) |

---

## Repositori Publik Lainnya di GitHub (`achmad-rufi`)
Selain proyek terdokumentasi di atas, beberapa proyek kode lain sudah tersedia publik di akun GitHub [achmad-rufi](https://github.com/achmad-rufi?tab=repositories):
* [ESP32-C3-RC-Boxer-Controller](https://github.com/achmad-rufi/ESP32-C3-RC-Boxer-Controller) (`C++`, MIT) — *ESP32-C3 Wi-Fi RC Car Controller (Boxer Transmitter Mode) with real-time WebSocket dashboard*
* [Smart-Building-Occupancy-Detection](https://github.com/achmad-rufi/Smart-Building-Occupancy-Detection) (`Jupyter Notebook`) — klasifikasi okupansi ruangan (*Random Forest*) berbasis sensor suhu, cahaya, dan CO₂
* [esp32-mqtt-control](https://github.com/achmad-rufi/esp32-mqtt-control) (`HTML` / `C++`) — kendali LED ESP32 via MQTT HiveMQ & dashboard web HTTPS
* [Control-Relay-for-pc](https://github.com/achmad-rufi/Control-Relay-for-pc) — skematik kendali relay PC berbasis ESP32
* [Making-arduino-minimum-system](https://github.com/achmad-rufi/Making-arduino-minimum-system) — skematik, layout PCB, dan model 3D ATmega328P-PU (EasyEDA)
* [Cara-pakai-Esp32-untuk-pertama-kali](https://github.com/achmad-rufi/Cara-pakai-Esp32-untuk-pertama-kali) (`C++`) — starter sketch ESP32 + LCD 16×2 I2C
* [PAKSA](https://github.com/achmad-rufi/PAKSA) (`HTML`) — simulator replay interaktif perlintasan kereta api JAVS18 / FX5U
* [El_Engineer](https://github.com/achmad-rufi/El_Engineer) (`Jupyter Notebook`) — catatan kuliah & web statis

---

## Dokumen Pendukung
* [Catatan Keputusan Arsitektur (ADRs)](docs/ARCHITECTURE_DECISIONS.md) — merangkum *trade-off* teknis berulang di balik jembatan otomasi Adobe, arsitektur keselamatan perlintasan kereta, dan desain protokol nirkabel ESP32.
* [Katalog Eksplorasi & Eksperimen Lainnya](docs/ADDITIONAL_EXPLORATIONS.md) — indeks topik eksperimen tambahan (UAV/drone, desain PCB, ETAP/PVsyst, otomasi konten, dan lab teknik elektro) yang tercatat di riwayat pengerjaan.

---

## Struktur Repositori
```text
engineering-portfolio/
├── README.md
├── docs/
│   ├── ARCHITECTURE_DECISIONS.md
│   ├── ADDITIONAL_EXPLORATIONS.md
│   └── projects/
│       ├── 01-iot-railway-monitoring-lora.md
│       ├── ...
│       └── 14-faceless-shorts-asset-pipeline.md
```
