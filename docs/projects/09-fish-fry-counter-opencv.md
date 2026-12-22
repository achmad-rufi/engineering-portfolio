# 09 — Aplikasi Penghitung Bibit Ikan Otomatis (OpenCV)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Computer Vision / Pengolahan Citra Digital |
| **Tech Stack** | Python, OpenCV |
| **Status** | Proyek mata kuliah Pengolahan Citra Digital (pipeline & presentasi) |
| **Sumber Riwayat** | ChatGPT (`Presentasi Penghitung Bibit Ikan`) |

---

## Ringkasan Proyek
Aplikasi penghitung jumlah bibit ikan secara otomatis dari citra digital sebagai proyek mata kuliah **Pengolahan Citra Digital**, menggantikan penghitungan manual dengan deteksi kontur terotomasi.

---

## Pipeline Pengolahan Citra

```mermaid
flowchart LR
    IMG["Original Image"] --> GRAY["Grayscale"]
    GRAY --> BLUR["Gaussian Blur"]
    BLUR --> TH["Thresholding"]
    TH --> MORPH["Morphological Process"]
    MORPH --> CONT["Contours Detection"]
    CONT --> OUT["Bounding Box + Total Count"]
```

---

## Tahapan Teknis
1. **Pra-pemrosesan:** Konversi citra ke skala keabuan (*Grayscale*) dan penghalusan derau dengan *Gaussian Blur*.
2. **Segmentasi:** Pemisahan objek bibit dari latar belakang via *Thresholding* dan pembersihan area (*Morphological Process*).
3. **Ekstraksi & Hitung:** Deteksi kontur (*Contours*), penggambaran *Bounding Box* pada tiap bibit terdeteksi, serta akumulasi jumlah totalnya.
