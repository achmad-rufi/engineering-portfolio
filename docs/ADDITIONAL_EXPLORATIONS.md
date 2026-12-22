# Katalog Eksplorasi & Eksperimen Tambahan

Halaman ini merangkum proyek kecil, eksperimen perangkat keras, simulasi kelistrikan, serta tugas laboratorium yang tercatat di judul dan cuplikan riwayat chat (di luar 14 proyek utama yang didokumentasikan mendalam di folder [projects/](projects/)).

> **Catatan cakupan:** Daftar di bawah disusun berdasarkan judul percakapan dan cuplikan folder *Project* pada akun ChatGPT sebagai peta cakupan teknis yang pernah dikerjakan.

---

## 1. Embedded Systems, Drone/UAV & Hardware Experiments
* **Drone & Flight Controller:** Perbandingan mapping **ArduPilot vs INAV**, eksperimen **Android sebagai Flight Controller** (gyro/GPS), diagram arsitektur drone jarak jauh 50 km (**ESP32 + LoRa + GPS**), sensor tekanan udara drone via RS485, serta penentuan bahan *propeller* 3D print (termasuk manajemen printer Bambu Lab).
* **RF, LoRa & Komunikasi Industri:** Uji kompatibilitas **LoRa SX1262 ↔ SX1278**, pengaruh PA/LNA pada SX1262, kecepatan transfer & legalitas frekuensi 915 MHz (SF7), proteksi petir antena LoRa, konversi **RS485 ke ESP32**, serta konfigurasi daya sensor roda **Frauscher**.
* **Elektronika Daya & Aktuator:** Rancangan **ESC Brushed 20A**, rangkaian **hot wire cutter 12V 60cm** dengan dimmer & buck converter untuk pemotongan EPS, kerja driver MOSFET **IRF520**, modifikasi *bypass* potensio speaker, serta pembacaan output trafo CCTV AC/DC.
* **Mikrokontroler & Pengujian:** Simulasi pengiriman data **load cell** via LoRa, sistem kontrol **pintu otomatis** berbasis mikrokontroler & sensor PIR, sistem minimum AVR dan program *interrupt* **ATmega328P**, kendali **relay & servo ESP32 lewat GSM/Blynk**, pemilihan modul GSM latensi rendah (penjadwalan TX 100 ms), serta setup **laptop sebagai server lokal**.
* **Desain PCB & Mekanik:** Perbandingan dan simulasi PCB di **Altium Designer** vs **EasyEDA**, serta eksplorasi pembuatan desain **3D CAD di SolidWorks menggunakan kode** (dan persiapan integrasi MCP SolidWorks COM di workstation lokal).

## 2. Sistem Tenaga Listrik, KP & Pengabdian (KKN)
* **Analisis Tenaga Listrik & Simulasi:** Simulasi PLTS menggunakan **PVsyst** (terkait Kerja Praktik), mitigasi *undervoltage* pada simulasi **ETAP**, analisis koordinasi proteksi **OCR** (*Over Current Relay*), gambar ulang denah gardu induk, serta perancangan **SLD (Single Line Diagram)** kelistrikan rumah.
* **Kerja Praktik (KP) & KKN:** Penyusunan dan perapian **Laporan Kerja Praktik**, verifikasi jalur kelistrikan, serta dokumentasi program **KKN** (*Laporan Proyek Warga* & rangkuman keahlian KKN).
* **Kendali & Pemrosesan Sinyal:** Perhitungan tuning **PID Ziegler-Nichols**, implementasi filter **FIR pada Arduino/ATmega328P**, klasifikasi robot **ABU Robocon**, dan penelitian kapasitor.

## 3. Otomasi AI, Konten & Riset Workflow
* **Otomasi AI & Agent Tooling:** Eksplorasi **Hermes Agent**, orkestrasi **n8n (9router)**, pembuatan **Custom GPT / Agent Skills**, pemasangan **agent-skills** (`addyosmani/agent-skills`), serta kajian arsitektur **CLI-Anything** (`HKUDS/CLI-Anything`).
* **Produksi Video & Ilustrasi:** Alur kerja *multi-audio track* YouTube Shorts, pemisahan objek dan penghapusan latar kartun di **Adobe Illustrator**, pengaturan kualitas **OBS Studio**, serta riset strategi konten Shorts.
