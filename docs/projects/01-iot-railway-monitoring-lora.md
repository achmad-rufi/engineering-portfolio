# 01 — IoT Railway Monitoring (LoRa & ESP32-S3)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | IoT / Embedded Systems / RF Telemetry |
| **Perangkat Keras** | ESP32-S3, Heltec HTIT-TX (Wireless Tracker), Modul MicroSD |
| **Protokol & Format** | LoRa, ASCII Aggregation, Binary Packet (220-byte), Binary v3 + HMAC (224-byte) |
| **Status** | Prototipe, pengujian MicroSD berhasil, & dokumentasi PRD terpaket |
| **Repositori Kode** | [achmad-rufi/IoT_Railway_Monitoring](https://github.com/achmad-rufi/IoT_Railway_Monitoring) |
| **Sumber Riwayat** | ChatGPT — *Iot project dan web* (`Simulasi LoRa ESP32 S3`) |

---

## Ringkasan Proyek
Prototipe sistem pemantauan jalur kereta api berbasis IoT yang mengirimkan telemetri melalui komunikasi jarak jauh **LoRa** menggunakan **Heltec HTIT-TX (Wireless Tracker)** dan kontroler **ESP32-S3**, disertai penyimpanan data lokal ke kartu **MicroSD**. Proyek ini juga dikemas menjadi struktur repositori rapi dan dokumen *Product Requirements Document* (PRD) progres pengembangan.

---

## Alur & Evolusi Protokol Komunikasi

```mermaid
flowchart LR
    TX["Heltec HTIT-TX / Node Sensor"] -->|"LoRa RF"| RX["ESP32-S3 Receiver / Controller"]
    RX -->|"SPI Logging"| SD["MicroSD Storage"]
```

Proyek mendokumentasikan evolusi format paket komunikasi:
1. **Format Agregasi ASCII** — format awal yang mudah dibaca manusia saat simulasi dan *debugging*.
2. **Paket Biner 220-byte** — format biner lebih ringkas untuk efisiensi *airtime* LoRa.
3. **Rancangan Protokol v3 (224-byte dengan HMAC)** — penambahan *Hash-based Message Authentication Code* untuk menjaga integritas dan autentikasi payload.

---

## Struktur Paket & Artefak yang Dihasilkan
* **Paket GitHub (`IoT_Railway_Monitoring_GitHub.zip`):**
  * `firmware/working/` — firmware kerja hasil pengujian.
  * `firmware/reference/` — kode referensi/pembanding.
  * `docs/` — dokumentasi teknis & progres.
  * `hardware/assets/` — aset dokumentasi perangkat keras.
* **Dokumen Progres (`PRD_Laporan_Progres_IoT_Railway_Monitoring`):** Tersedia dalam format `.docx`, `.txt`, `.md`, dan `.zip`.
* **Hasil Uji Tercatat:** Pengujian baca/tulis **MicroSD** telah berhasil diverifikasi.
