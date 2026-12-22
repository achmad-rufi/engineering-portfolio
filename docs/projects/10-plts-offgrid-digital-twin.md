# 10 — Digital Twin Dashboard PLTS Off-Grid

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Web Application / Renewable Energy Simulation |
| **Backend & Database** | Python Flask (`app.py`), SQLite (`telemetry.db`), Pandas, OpenPyXL |
| **Frontend** | HTML / CSS (`templates/index.html`, `static/style.css`) |
| **Status** | Implementasi dashboard simulasi lengkap (disimpan di ChatGPT Canvas `Plts Web Dashboard Full`) |
| **Sumber Riwayat** | ChatGPT (`Digital twin PLTS offgrid`) |

---

## Ringkasan Proyek
Aplikasi web *Digital Twin* (`plts_dashboard_full`) untuk memodelkan, mensimulasikan, dan memantau perilaku pembangkit listrik tenaga surya (**PLTS Off-Grid**) secara interaktif lengkap dengan basis data telemetri lokal dan fitur ekspor laporan.

---

## Arsitektur Aplikasi

```mermaid
flowchart TB
    UI["Web Dashboard (HTML/CSS + Dark Mode + Fast-Sim Controls)"] <-->|"HTTP / Flask Routes"| APP["Flask Backend (app.py)"]
    APP <-->|"Simpan & Query Telemetri"| DB["SQLite (telemetry.db)"]
    APP -->|"Pandas / OpenPyXL"| EXP["Ekspor Laporan (CSV / XLSX)"]
```

---

## Fitur Utama
* **Simulasi Parameter PLTS:** Pemodelan kurva iradiasi surya, tegangan dan daya keluaran PV, profil beban harian/bulanan, serta status pengisian baterai (**SOC 20–100%**).
* **Kontrol Interaktif:** Mendukung kontrol simulasi cepat (*fast-simulation*) dan tampilan *dark mode*.
* **Persistensi & Ekspor Data:** Seluruh data simulasi disimpan di **SQLite (`telemetry.db`)** dan dapat diekspor ke format **CSV** maupun **Excel (`.xlsx`)** menggunakan Pandas dan OpenPyXL.
