# 05 — Diagnostik & Perbaikan Heltec LoRa Tracker V1.2

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Hardware Diagnostics & Repair / RF |
| **Board Target** | Heltec Wireless Tracker V1.2 (chipset LoRa SX1262) |
| **Gejala Kerusakan** | Jalur input USB-C 5V terkena tegangan 12V; asap di sekitar port; rail 3.3V short (`0.8 Ω`) |
| **Status** | Diagnostik komponen selesai & rencana uji terpisah SX1262 |
| **Sumber Riwayat** | ChatGPT (`Kerusakan LoRa Tracker`) |

---

## Ringkasan Kasus
Studi diagnostik kerusakan perangkat keras pada papan **Heltec Wireless Tracker V1.2** setelah port USB-C 5V tidak sengaja teraliri tegangan **12V**. Akibatnya muncul asap di area USB-C dan pengukuran multimeter menunjukkan hubung singkat (*short*) sebesar **0,8 Ω** pada jalur daya **3,3V**.

---

## Prosedur Diagnostik yang Dilakukan
1. **Inspeksi Visual Makro PCB:** Identifikasi IC manajemen daya dan regulator di sekitar area input daya (`LTH7R`, `A19T`, `9A2A`).
2. **Isolasi Jalur 3,3V:** Penelusuran komponen semikonduktor yang mengalami *short* pada rail 3,3V agar tidak merusak transceiver LoRa.
3. **Rencana Uji Pemulihan Transceiver:** Menyusun skema pengujian modul **SX1262** secara terpisah menggunakan **ESP32-S3 eksternal** guna memastikan apakah IC radio LoRa masih selamat.
