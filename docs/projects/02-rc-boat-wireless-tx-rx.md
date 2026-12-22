# 02 — RC Boat Wireless TX/RX (ESP32 + nRF24L01)

[← Kembali ke Daftar Portofolio](../../README.md)

| Atribut | Detail |
|---|---|
| **Kategori** | Embedded Systems / Wireless Robotics |
| **Perangkat Keras TX** | ESP32, Dual Joystick (Throttle & Steering), Steering Trim, Reverse Switch, Buzzer, nRF24L01 |
| **Perangkat Keras RX** | ESP32-C3, nRF24L01, ESC Motor, 2× Rudder Servo |
| **Status** | Firmware TX/RX & dokumentasi repo terpaket (`RC_Boat_TX_RX_GitHub.zip`) |
| **Repositori Kode** | [achmad-rufi/RC_Boat_TX_RX](https://github.com/achmad-rufi/RC_Boat_TX_RX) |
| **Sumber Riwayat** | ChatGPT — *Tanya apa aja* (`Rapikan Proyek RX TX`) |

---

## Ringkasan Proyek
Perapian dan standardisasi kode kendali nirkabel kapal RC dari dua file awal (`TX1.ino` dan `rx1.ino`) menjadi struktur proyek repositori yang terorganisir, lengkap dengan mekanisme keselamatan *failsafe* dan *motor ramp*.

---

## Arsitektur Sistem

```mermaid
flowchart LR
    IN["Joystick, Trim & Reverse Switch"] --> TX["TX: ESP32 + Buzzer"]
    TX -->|"nRF24L01 2.4 GHz"| RX["RX: ESP32-C3"]
    RX -->|"Motor Ramp + Failsafe"| ESC["ESC Motor"]
    RX --> SERVO["2x Rudder Servo"]
```

---

## Komponen & Struktur Repositori (`RC_Boat_TX_RX_GitHub.zip`)
Paket kode terdiri atas 8 file terstruktur:
* `TX/TX.ino` — akuisisi input joystick *throttle* & *steering*, penyesuaian *trim* kemudi, sakelar *reverse*, indikator *buzzer*, serta transmisi paket via `nRF24L01`.
* `RX/RX.ino` — penerimaan paket pada **ESP32-C3**, kendali ESC dengan *motor ramp* (akselerasi bertahap), kendali **2 servo kemudi**, dan **failsafe** saat sinyal terputus.
* `WIRING.md` — panduan pengkabelan pin TX dan RX.
* `COMMUNICATION_PROTOCOL.md` — spesifikasi struktur data komunikasi nirkabel.
* `TESTING_CHECKLIST.md` — daftar langkah uji fungsional & keselamatan.
* `README.md`, `MANIFEST.md`, `.gitignore` — dokumentasi repositori dan kebersihan proyek.
