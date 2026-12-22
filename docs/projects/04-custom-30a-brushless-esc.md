# 04 — Custom 30A Brushless ESC (STM32)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Power Electronics / Motor Control |
| **Target Motor & Daya** | Outrunner BLDC 2200KV, Baterai LiPo 3S, Arus Nominal 30A |
| **Kontroler & Driver** | STM32 MCU, Full-Bridge MOSFET 40–60V, Gate Driver (`IR2101` / `DRV8302`) |
| **Alat Uji** | DIY Osiloskop berbasis Raspberry Pi Pico |
| **Status** | Rancangan teknik & strategi firmware/pengujian |
| **Sumber Riwayat** | ChatGPT — *Iot project dan web* (`Rancang ESC 30A Brushless`) |

---

## Ringkasan Proyek
Perancangan *Electronic Speed Controller* (ESC) 30A *custom* dari tingkat komponen daya hingga algoritma komutasi untuk menggerakkan motor *brushless* 2200KV pada konfigurasi 3S LiPo, dengan rencana verifikasi sinyal menggunakan osiloskop DIY berbasis Raspberry Pi Pico.

---

## Topologi Daya & Kendali

```mermaid
flowchart LR
    MCU["STM32 (16 kHz PWM + Zero-Cross)"] --> GD["Gate Driver (IR2101 / DRV8302)"]
    GD --> INV["3-Phase MOSFET Full-Bridge (40-60V)"]
    INV --> BLDC["Motor BLDC 2200KV (3S LiPo)"]
    BLDC -->|"Back-EMF Sensing"| MCU
    INV -->|"Current Sensing"| MCU
```

---

## Spesifikasi Teknis yang Dirancang
* **Tahap Daya (Power Stage):** Jembatan penuh 3-fasa (*3-phase full-bridge*) menggunakan MOSFET berating tegangan 40–60V dan pemilihan *gate driver* (`IR2101` atau `DRV8302`).
* **Algoritma Komutasi:** Komutasi trapesium **6-step tanpa sensor (*sensorless*)** dengan deteksi *zero-crossing* **back-EMF** pada frekuensi **PWM 16 kHz**.
* **Proteksi & Pemantauan:** Integrasi pembacaan sensor arus (*current sensing*) untuk pengamanan beban.
* **Metodologi Pengujian:** Memanfaatkan **Raspberry Pi Pico** sebagai osiloskop DIY guna mengamati bentuk gelombang PWM dan sinyal fasa selama eksperimen.
