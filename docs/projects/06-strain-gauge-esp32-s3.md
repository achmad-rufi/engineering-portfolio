# 06 — Akuisisi Sensor Strain Gauge dengan ESP32-S3

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Instrumentation / Embedded Sensing |
| **Perangkat Keras** | Sensor Foil BF350-3AA, Modul Amplifier Y3 Strain Gauge, Pembagi Tegangan (10 kΩ & 22 kΩ), ESP32-S3 (`GPIO5`) |
| **Status** | Setup eksperimental, pembacaan Serial Monitor & panduan kalibrasi |
| **Repositori Terkait** | [achmad-rufi/IoT_Railway_Monitoring](https://github.com/achmad-rufi/IoT_Railway_Monitoring) |
| **Sumber Riwayat** | ChatGPT — *Iot project dan web* (`Penjelasan Sensor Strain Gauge`) |

---

## Ringkasan Proyek
Eksperimen pengukuran regangan mekanis (*bending strain*) menggunakan sensor foil **BF350-3AA** yang ditempel pada penggaris uji dan diperkuat oleh modul amplifier **Y3 Strain Gauge**, lalu dibaca oleh ADC **ESP32-S3**.

---

## Rangkaian Antarmuka & Akuisisi

```mermaid
flowchart LR
    SG["Foil Strain Gauge BF350-3AA (Penggaris)"] --> AMP["Modul Amplifier Y3"]
    AMP -->|"Output Tegangan"| DIV["Pembagi Tegangan 10k / 22k Ohm"]
    DIV -->|"GPIO5 (ADC Aman 3.3V)"| ESP["ESP32-S3"]
    ESP --> PC["Serial Monitor (V_OUT, Delta V)"]
```

---

## Detail Implementasi
* **Proteksi Level Tegangan ADC:** Keluaran modul Y3 diturunkan melalui pembagi tegangan resistor **10 kΩ dan 22 kΩ** menuju **`GPIO5`** pada ESP32-S3 agar berada dalam batas aman ADC 3.3V.
* **Telemetri & Kalibrasi:** Firmware mencetak nilai tegangan keluaran (`V_OUT`) dan selisih perubahan tegangan (`Delta V`) melalui Serial Monitor untuk kalibrasi respons pembebanan lentur.
