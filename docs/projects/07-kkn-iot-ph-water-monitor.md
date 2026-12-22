# 07 — IoT Portable pH & Water-Level Monitor (KKN)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | IoT / Pengabdian Masyarakat (KKN) |
| **Perangkat Keras** | ESP32, Sensor pH, Sensor Ultrasonik, SIM800L GSM, 5 Push Button, LCD I2C, Relay 2-Channel, Buzzer, 3 LED |
| **Mode Operasi** | Offline Mandiri (LCD + Tombol Fisik) & Online IoT/Telegram via GSM |
| **Status** | Desain sistem & logika antarmuka lapangan |
| **Repositori Kode** | [achmad-rufi/Portable-tool-for-measuring-pH-and-IOT-in-fish-ponds](https://github.com/achmad-rufi/Portable-tool-for-measuring-pH-and-IOT-in-fish-ponds) |
| **Sumber Riwayat** | ChatGPT (`IoT PH Sensor Design`) |

---

## Ringkasan Proyek
Perancangan alat ukur kualitas air (pH) dan ketinggian air portabel untuk membantu **petani serta peternak/pembudidaya ikan** pada program **KKN**. Perangkat dirancang tetap dapat dipakai langsung di lapangan tanpa sinyal internet, sekaligus mendukung mode pelaporan IoT jarak jauh.

---

## Arsitektur Sistem & Antarmuka Pengguna

```mermaid
flowchart TB
    SENS["Sensor pH + Sensor Ultrasonik"] --> ESP["ESP32 Controller"]
    BTN["5 Tombol: Sawah | Sumur | Kolam/IoT | OK | Calibrate"] --> ESP
    ESP --> UI["LCD I2C + Buzzer + 3 LED (Asam / Aman / Basa)"]
    ESP --> REL["Relay 2-Channel"]
    ESP <-->|"Mode Online"| GSM["SIM800L GSM -> IoT / Telegram"]
```

---

## Fitur Kunci
* **Mode Kontekstual 5 Tombol:** Pemilihan cepat profil penggunaan (`Sawah`, `Sumur`, `Kolam/IoT`), konfirmasi (`OK`), dan kalibrasi sensor di tempat (`Calibrate`).
* **Peringatan Offline Mandiri:** Evaluasi langsung kondisi air (asam / aman / basa) lengkap dengan indikator 3 LED, buzzer, serta saran penanganan di layar LCD I2C.
* **Konektivitas Lapangan SIM800L:** Mengakomodasi area tanpa Wi-Fi melalui jaringan seluler GSM untuk pemantauan jarak jauh maupun notifikasi Telegram.
* **Kendali Aktuator:** Dilengkapi modul **relay 2-channel** untuk automasi pompa atau aerator berdasarkan ambang batas pH dan ketinggian air.
