# 14 — Pipeline Aset Video Short 9:16 (Karakter & Latar Terpisah)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Media Production / Motion Graphics Workflow |
| **Format Target** | Video Vertikal 9:16 (Shorts / Reels) untuk Adobe Premiere Pro |
| **Aset** | Karakter PNG Transparan + Latar Kosong 9:16 (serta aset latar bertema di Antigravity) |
| **Status** | Alur produksi aset multi-layer |
| **Sumber Riwayat** | ChatGPT — *konten* (`Buat Maskot Dancein`) & Antigravity (`ab8b8b77-...`) |

---

## Ringkasan Proyek
Perancangan standar aset berlapis (*multi-layer*) untuk produksi video edukasi/narasi *faceless* berformat vertikal **9:16** di **Adobe Premiere Pro**. Alih-alih memakai satu gambar gabungan statis, setiap adegan dipisah antara latar belakang kosong dan karakter PNG transparan sehingga karakter dapat dianimasikan bebas tanpa merusak latar.

---

## Struktur Layer Adegan

```mermaid
flowchart TB
    L4["Layer 4: Objek Tambahan / Teks / Efek"]
    L3["Layer 3: Karakter B (PNG Transparan, mis. Thomas Edison)"]
    L2["Layer 2: Karakter A (PNG Transparan, mis. Nikola Tesla)"]
    L1["Layer 1: Background Laboratorium Kosong (9:16)"]
    L1 --> L2 --> L3 --> L4
```

---

## Penerapan di Pipeline Produksi
* Pada sesi **ChatGPT (`Buat Maskot Dancein`)**, ditetapkan struktur 4-layer untuk adegan bertema **Nikola Tesla & Thomas Edison** serta aturan konsistensi desain karakter 9:16 tanpa menyatukan karakter ke latar.
* Pada sesi **Antigravity (`ab8b8b77-...`)**, pipeline ini dilengkapi dengan serangkaian latar 9:16 *soft-depth* (`grocery`, `hospital`, `japan_office`, `japan_train`, `swiss_train`, `usa_city`, `pothole_road`, `mystery_street`, `heaven`) yang langsung siap dikomposisikan bersama maskot di **Danceine AI Bridge**.
