# 08 — Sistem Perlintasan Kereta Api Otomatis (ITERA × PT KAI)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Industrial Automation / PLC & Computer Vision |
| **Kolaborasi** | Tim Hiliriset ITERA × PT Kereta Api Indonesia (PT KAI) |
| **Kendali Vital (PLC)** | Mitsubishi FX5U-32MT/ES (GX Works3), 4× Sensor Roda JAVS18-1022K (`A1/A2/B1/B2`), Motor Palang HOULE 180W 24V DC, Limit Switch |
| **Pemantauan Non-Vital** | Intel NUC (Python GUI, Data Logger, Deteksi Objek YOLO) |
| **Status** | Proyek berjalan: Master PRD Rev. B, Dokumen Pra-DED / BED Tahap I, & Presentasi Akhir |
| **Simulator Replay** | [achmad-rufi/PAKSA](https://github.com/achmad-rufi/PAKSA) (HTML/SVG simulator 14 skenario JAVS18 / FX5U) |
| **Sumber Riwayat** | ChatGPT — *All about kuliah* (`Validasi Sensor JAVS18-1022K`, `Proyek BED Dosen`, `Pembahasan Soal Robotika`) |

---

## Ringkasan Proyek
Pengembangan sistem palang pintu perlintasan sebidang kereta api otomatis oleh **Tim Hiliriset ITERA** bersama **PT Kereta Api Indonesia (PT KAI)**. Sistem memadukan keandalan PLC industri untuk logika keselamatan palang dan komputer mini Intel NUC untuk antarmuka operator, logging, serta pemantauan visual berbasis YOLO.

---

## Arsitektur Sistem (Pemisahan Jalur Vital & Non-Vital)

```mermaid
flowchart LR
    SENS["4x Sensor Roda JAVS18-1022K (A1, A2, B1, B2)"] -->|"Jalur Vital"| PLC["PLC Mitsubishi FX5U-32MT/ES"]
    LS["Limit Switch Palang"] --> PLC
    PLC -->|"Kendali Motor"| MOT["Motor Palang HOULE 180W 24V DC"]
    PLC <-->|"Telemetry / Status"| NUC["Intel NUC (Python GUI + Logger)"]
    CAM["Kamera Pemantau"] -->|"Jalur Non-Vital"| YOLO["YOLO Computer Vision on NUC"]
```

---

## Ruang Lingkup Rekayasa yang Tercatat
* **Evaluasi Antarmuka Sensor (`Master PRD Rev. B`):** Pengkajian skema koneksi 4 sensor gandar/roda **JAVS18-1022K** dengan membandingkan pendekatan *parallel RS485 bus wiring* vs. input pulsa *High-Speed Counter* (HSC) ke PLC FX5U.
* **Basic Engineering Design (BED Tahap I / Pra-DED):** Penyelarasan dokumen teknis (`BED (1).pdf` & presentasi `Sensor hiliriset.pptx`) terkait pemisahan jalur **vital vs. non-vital**, alokasi waktu keselamatan, dan jarak penempatan sensor (**475 m**) sesuai batas kecepatan operasi.
* **Integrasi & Diseminasi:** Penyusunan materi kemajuan dan presentasi akhir proyek (*PPT Kemajuan project Robotika*).
