# 03 — Universal Multi-Vehicle RC Remote (nRF24L01+ PA/LNA)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Embedded Systems / RF Hardware Design |
| **Transmitter (TX)** | ESP32, nRF24L01+ PA/LNA, Dual Analog Joystick, Switch & Potensiometer, OLED 0.96" |
| **Receiver (RX)** | Arduino Nano / ESP32-C3 Mini, nRF24L01+ PA/LNA |
| **Catu Daya** | Baterai 3S 18650 + Step-Down MINI560 (5–20V ke 3.3V 5A) |
| **Status** | Desain arsitektur & PRD |
| **Sumber Riwayat** | ChatGPT — *Iot project dan web* (`Rancangan Remote RC nRF`) |

---

## Ringkasan Proyek
Perancangan *remote control* RC universal lintas wahana (**pesawat RC, kapal RC, dan mobil RC**) dengan target jangkauan komunikasi hingga **1 km** menggunakan modul **nRF24L01+ PA/LNA**, antarmuka layar **OLED 0.96 inci**, dan sistem daya teregulasi arus tinggi.

---

## Arsitektur Perangkat Keras

```mermaid
flowchart TB
    BAT["Baterai 3S 18650"] --> REG["MINI560 Buck Converter (3.3V / 5A)"]
    REG --> ESP["ESP32 TX Controller"]
    REG --> RF["nRF24L01+ PA/LNA"]
    UI["Dual Joystick + Switches + Pots"] --> ESP
    ESP --> OLED["OLED 0.96 inch"]
    ESP <-->|"SPI"| RF
    RF -.->|"RF 2.4 GHz (Target 1 km)" .-> RX["RX: Arduino Nano / ESP32-C3 Mini"]
```

---

## Poin Desain Utama
* **Dukungan Multi-Wahana:** Konfigurasi kanal fleksibel untuk kebutuhan kontrol pesawat, kapal, maupun mobil RC.
* **Stabilitas Catu Daya RF:** Menggunakan konverter step-down **MINI560** (input 5–20V, output 3.3V hingga 5A) dari baterai 3S 18650 agar modul **PA/LNA** tidak mengalami *brownout* saat puncak transmisi.
* **Antarmuka Operator:** Dilengkapi dua *analog joystick*, sakelar tambahan, potensiometer *trim/aux*, serta layar **OLED 0.96"** untuk status kanal dan telemetri dasar.
