# 12 — Danceine AI Bridge (Ekstensi CEP Adobe Premiere Pro)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Creative Tooling / Adobe CEP Extension & Video Automation |
| **Target Host** | Adobe Premiere Pro (`PPRO [24.0,99.9]`, CSXS 12.0) |
| **Tech Stack** | HTML/CSS/JS Panel, Node.js HTTP Bridge (`127.0.0.1:48920`), ExtendScript (`index.jsx`), Python Helpers, MCP Server (`premiere-bridge`) |
| **Status** | Selesai dibangun & terpasang di lokal (`com.danceine.bridge.cep`) |
| **Sumber Riwayat** | Antigravity (`ab8b8b77-afc1-400c-a437-4e4a5b172dc9`) |

---

## Ringkasan Proyek
Ekstensi panel kustom (**Danceine AI Bridge**) di dalam **Adobe Premiere Pro** yang menghubungkan timeline editing langsung dengan AI agent melalui server MCP (`premiere-bridge`) dan HTTP bridge lokal. Dibangun agar produksi video *faceless* tetap menghasilkan proyek Premiere Pro yang **100% dapat diedit manual** oleh kreator (klip, keyframe, teks, dan audio tidak dikunci menjadi render datar).

---

## Arsitektur Jembatan Lokal

```mermaid
flowchart LR
    AGENT["AI Agent / MCP Client"] <-->|"MCP (premiere-bridge)"| HTTP["Node.js HTTP Bridge (127.0.0.1:48920)"]
    UI["Panel CEP HTML/JS (Danceine AI Bridge)"] <--> HTTP
    HTTP -->|"Serialized Queue + URI Encode"| JSX["ExtendScript Host (host/index.jsx)"]
    JSX <--> PPRO["Adobe Premiere Pro Timeline"]
    PY["Python Helpers (asset_gen, text_render, voice_analyze)"] --> HTTP
```

---

## Komponen & Fitur Utama
* **12 Metode RPC ExtendScript (`bridge.js`):** `ping`, `getTimeline`, `importFiles`, `placeClip`, `placeAudioClip`, `importMogrt`, `applyPreset`, `applyKeyframes`, `setPlayhead`, `importFileDirect`, `deleteClips`, dan `evalRaw`.
* **Modul Helper Python (`python/`):** `asset_gen.py`, `text_render.py`, dan `voice_analyze.py` untuk membantu analisis suara di timeline serta pembuatan aset visual/teks.
* **Integrasi Template & Preset Teks (`templates/`):**
  * Template Motion Graphics: `trending text double layer.mogrt`.
  * Ekstraksi `500 Text Presets.prfpset` menjadi `presets_500.json` berisi **501 preset** dalam 5 kategori (`Bounce`, `Cinematic`, `Glitch`, `Slide`, `Smooth`).
* **Pustaka Aset & SFX:** Terhubung dengan aset maskot lokal (`D:\Editing Vidio\premiere\Danceine`), preset gerak maskot, menu prompt generator berbasis konteks suara timeline, serta browser *Sound Effect* (`D:\Editing Vidio\bahan jadi`).
