# Architecture Decision Records (ADRs)

Dokumen ini mencatat keputusan arsitektur kunci yang muncul lintas proyek beserta alasan teknis, alternatif yang dipertimbangkan, dan konsekuensinya.

---

## ADR-001: Pemisahan Jalur Vital PLC vs. Jalur Non-Vital NUC/Vision pada Perlintasan Kereta Api

* **Proyek terkait:** [08-railway-level-crossing-plc-vision.md](projects/08-railway-level-crossing-plc-vision.md)
* **Status:** Accepted (Pra-DED / Basic Engineering Design Tahap I)

### Konteks
Sistem perlintasan sebidang otomatis (Tim Hiliriset ITERA × PT KAI) menggabungkan deteksi gandar/roda kereta (`4× JAVS18-1022K`), kendali palang motor (`HOULE 180W 24V DC` + *limit switch*), serta analitik visual berbasis kamera (`Intel NUC` + `YOLO` + GUI logger). Perangkat berbasis PC/OS rentan mengalami *hang*, *boot delay*, atau lonjakan latensi inferensi, sedangkan kendali palang dan sinyal peringatan memiliki kebutuhan keselamatan deterministik.

### Keputusan
Memisahkan jalur kendali menjadi dua domain tegas:
1. **Jalur Vital (Deterministik):** Deteksi sensor `A1/A2/B1/B2`, logika keselamatan palang, dan penggerak motor ditangani langsung oleh **PLC Mitsubishi FX5U-32MT/ES**.
2. **Jalur Non-Vital:** **Intel NUC** (Python GUI, pencatatan log, dan deteksi objek YOLO) ditempatkan pada lapisan pemantauan/analitik tanpa menjadi syarat tunggal turunnya palang.

### Alternatif yang Dipertimbangkan
* **Kendali penuh lewat PC/Intel NUC via modul I/O USB/Ethernet:** Lebih fleksibel untuk pembaruan logika Python, namun ditolak karena ketergantungan pada sistem operasi umum meningkatkan risiko kegagalan waktu-nyata (*real-time*).

### Konsekuensi
* Keandalan keselamatan palang terjaga oleh eksekusi siklik PLC industri.
* Alokasi waktu keselamatan dan desain jarak sensor (`475 m`) pada dokumen *Basic Engineering Design* (BED) menjadi terukur dan selaras dengan standar perkeretaapian.

---

## ADR-002: Jembatan HTTP Lokal + ExtendScript (CEP) dibanding Ekspor Video/Gambar Tertutup untuk Tooling Adobe

* **Proyek terkait:** [12-danceine-premiere-cep-bridge.md](projects/12-danceine-premiere-cep-bridge.md), [13-antigravity-illustrator-cep-bridge.md](projects/13-antigravity-illustrator-cep-bridge.md)
* **Status:** Accepted (Implemented locally)

### Konteks
Dalam alur produksi video *faceless* dan aset ilustrasi karakter, hasil *render* video final (`.mp4`) atau gambar datar (`.png`) tidak bisa diubah lagi per elemen di timeline atau kanvas (posisi teks, keyframe maskot, SFX, maupun pemisahan bagian tubuh karakter).

### Keputusan
Membangun ekstensi **Adobe CEP** yang menjalankan server HTTP lokal terisolasi per aplikasi (`127.0.0.1:48920` untuk Premiere Pro, `127.0.0.1:48921` untuk Illustrator) dengan antrean perintah (*promise queue*) menuju **ExtendScript (`.jsx`)**, serta diekspos ke AI agent melalui MCP server.

### Alternatif yang Dipertimbangkan
* **Render video otomatis penuh lewat Python/FFmpeg:** Cepat untuk keluaran final, tetapi ditolak karena kreator kehilangan kendali penyuntingan manual pada track video, audio, `.mogrt`, dan kurva keyframe di Premiere Pro.
* **Berbagi satu port bridge untuk kedua aplikasi Adobe:** Ditolak karena menyebabkan konflik port saat Premiere Pro dan Illustrator dibuka bersamaan.

### Konsekuensi
* Semua aset yang dimasukkan ke timeline Premiere Pro (`.mogrt`, klip maskot, preset keyframe dari `.prfpset`, audio SFX) dan layer vektor di Illustrator (`asd.ai`) tetap 100% dapat diedit manual.
* Pemisahan port (`48920` dan `48921`) memungkinkan alur kerja lintas aplikasi berjalan paralel.
* Menuntut antrean eksekusi berurutan (*serialized promise queue*) di `bridge.js` agar panggilan ExtendScript paralel tidak bertabrakan.

---

## ADR-003: Evolusi Protokol Paket Biner + Failsafe pada Link Nirkabel ESP32

* **Proyek terkait:** [01-iot-railway-monitoring-lora.md](projects/01-iot-railway-monitoring-lora.md), [02-rc-boat-wireless-tx-rx.md](projects/02-rc-boat-wireless-tx-rx.md)
* **Status:** Accepted

### Konteks
Aplikasi telemetri rel kereta (LoRa ESP32-S3) dan kendali kapal RC (nRF24L01 ESP32 ↔ ESP32-C3) beroperasi pada kanal RF dengan keterbatasan *payload* dan potensi kehilangan paket (*packet loss*) atau interferensi.

### Keputusan
* Pada **IoT Railway Monitoring**, beralih dari agregasi ASCII menuju format paket biner terstruktur (220-byte menuju rancangan v3 224-byte dengan **HMAC** untuk integritas/autentikasi data).
* Pada **RC Boat TX/RX**, menerapkan kontrol *motor ramp* dan *failsafe* otomatis di sisi penerima (`RX.ino`) saat sinyal dari `TX.ino` terputus.

### Alternatif yang Dipertimbangkan
* **JSON/ASCII penuh tanpa autentikasi:** Mudah dibaca saat *debugging*, namun boros *airtime* LoRa dan rentan korup/spoofing tanpa verifikasi integritas.
* **Kendali langsung tanpa failsafe di RX:** Berisiko kapal/aktuator terus melaju pada perintah terakhir saat koneksi terputus.

### Konsekuensi
* Ukuran paket RF lebih ringkas dan integritas data lebih terjaga pada v3.
* Perlu keselarasan versi struktur paket antara firmware pemancar dan penerima serta dokumen spesifikasi (`COMMUNICATION_PROTOCOL.md`).

---

## ADR-004: Mode Ganda Offline Manual & Online IoT pada Perangkat KKN Pedesaan

* **Proyek terkait:** [07-kkn-iot-ph-water-monitor.md](projects/07-kkn-iot-ph-water-monitor.md)
* **Status:** Accepted (Design stage)

### Konteks
Alat ukur pH dan ketinggian air untuk petani/peternak di lokasi KKN sering dioperasikan di area dengan sinyal seluler lemah atau oleh pengguna yang tidak selalu ingin membuka aplikasi ponsel.

### Keputusan
Merancang perangkat berbasis **ESP32 + SIM800L** dengan **5 tombol fisik khusus** (`Sawah`, `Sumur`, `Kolam/IoT`, `OK`, `Calibrate`), **LCD I2C**, **3 LED indikator**, dan **buzzer** sehingga alat tetap berfungsi penuh secara **offline mandiri** (menampilkan status asam/aman/basa beserta saran penanganan di LCD) sekaligus mendukung pengiriman data/notifikasi jarak jauh (IoT/Telegram) saat jaringan GSM tersedia.

### Alternatif yang Dipertimbangkan
* **Full cloud-only (tanpa LCD/tombol):** Biaya komponen sedikit lebih rendah, tetapi alat menjadi tidak berguna di lokasi tanpa sinyal seluler.

### Konsekuensi
* Kegunaan perangkat di lapangan meningkat drastis tanpa ketergantungan mutlak pada jaringan internet.
* Logika firmware harus mengelola transisi mode fisik (`Sawah`/`Sumur`/`Kolam`) serta kalibrasi sensor secara lokal di mikrokontroler.
