# 11 — AI Asisten Pribadi Lokal (FastAPI + Ollama)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Backend / Local AI Infrastructure |
| **Tech Stack** | Python, FastAPI, Uvicorn (`127.0.0.1:8000`), Ollama (rencana Tahap 2) |
| **Lokasi Proyek** | Windows (`C:\AI_Assistant`) |
| **Status** | Arsitektur & server lokal Tahap 1 |
| **Sumber Riwayat** | ChatGPT (`Desain AI Asisten Lokal`) |

---

## Ringkasan Proyek
Perancangan asisten AI pribadi yang berjalan sepenuhnya di komputer lokal (*self-hosted* pada Windows). Awalnya dirancang menggunakan antarmuka bot Telegram (`@BotFather`), lalu diputuskan beralih menjadi **web server lokal berbasis FastAPI** agar lebih privat, fleksibel, dan siap disambungkan ke model bahasa lokal.

---

## Peta Jalan Arsitektur

```mermaid
flowchart LR
    CLIENT["Browser / Klien Lokal"] <-->|"HTTP :8000"| API["FastAPI + Uvicorn (Tahap 1)"]
    API <-->|"Rencana Integrasi"| LLM["Ollama + Local LLM (Tahap 2)"]
```

---

## Tahapan Pengembangan
* **Tahap 1 (Fondasi Server):** Menyiapkan struktur aplikasi di `C:\AI_Assistant` menggunakan **Python FastAPI + Uvicorn** pada alamat lokal `http://127.0.0.1:8000`.
* **Tahap 2 (Integrasi Model Lokal):** Menghubungkan endpoint FastAPI ke **Ollama** agar pemrosesan LLM berjalan lokal tanpa ketergantungan API eksternal.
