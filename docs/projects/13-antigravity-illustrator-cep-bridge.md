# 13 — Antigravity Illustrator Bridge (Ekstensi CEP Adobe Illustrator)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Creative Tooling / Vector Graphics Automation |
| **Target Host** | Adobe Illustrator (`ILST [24.0,99.9]`, CSXS 9.0) |
| **Tech Stack** | HTML/CSS/JS Panel (3 Tab), Node.js HTTP Bridge (`127.0.0.1:48921`), ExtendScript (`index.jsx`), MCP Server (`illustrator-bridge`) |
| **Status** | Selesai dibangun & terpasang di lokal (`com.antigravity.illustrator.bridge`) |
| **Sumber Riwayat** | Antigravity (`9ca79089-31fd-4065-ad69-ab90cd1df6ce`) |

---

## Ringkasan Proyek
Ekstensi panel CEP **Antigravity Illustrator Bridge** untuk mengendalikan **Adobe Illustrator** secara *live* lewat HTTP bridge lokal dan MCP server (`illustrator-bridge`). Port dijalankan pada `127.0.0.1:48921` (terpisah dari bridge Premiere Pro di `48920`) agar alur kerja vektor dan video dapat berjalan bersamaan.

---

## Arsitektur & Fitur Panel

```mermaid
flowchart LR
    AGENT["AI Agent / MCP Client"] <-->|"MCP (illustrator-bridge)"| HTTP["Node.js HTTP Bridge (127.0.0.1:48921)"]
    PANEL["Panel CEP 3-Tab (Dokumen | Quick Tools | Bridge)"] <--> HTTP
    HTTP -->|"ExtendScript RPC"| JSX["ExtendScript Host (host/index.jsx)"]
    JSX <--> ILST["Adobe Illustrator Document / Layers / Artboards"]
```

* **11 Metode RPC ExtendScript:** `ping`, `getDocument`, `newDocument`, `manageArtboard`, `manageLayer`, `createShape`, `createText`, `placeFile`, `editSelection`, `exportDocument`, dan `evalRaw`.
* **UI Panel 3 Tab:**
  1. **Dokumen:** Kontrol seleksi (*Center Artboard*, *Group/Ungroup*, duplikat, inspeksi tree, hapus), manajemen Artboard & Layer interaktif (*Show/Hide*, *Lock/Open*), dan pembuatan dokumen baru.
  2. **Quick Tools:** Pembuatan bentuk vektor cepat (`rect`, `rounded_rect`, `ellipse`, `polygon`, `star`), penambahan teks, dan ekspor artboard aktif (`PNG`, `SVG`, `PDF`, `JPG`).
  3. **Bridge:** Pemantauan status koneksi `127.0.0.1:48921` dan log perintah langsung.

---

## Studi Kasus Pemakaian: Pemisahan Karakter ke 12 Layer Vektor (`asd.ai`)
Ekstensi dan alur kerja ini digunakan untuk memecah satu gambar karakter raster menjadi **12 objek vektor terpisah per bagian** (`01_Toolbox` hingga `12_Gear_Small`, ditambah layer referensi terkunci `00_Reference`) pada dokumen `asd.ai` (dengan cadangan `asd_backup.ai`) agar setiap bagian tubuh karakter dapat digerakkan terpisah untuk animasi.
