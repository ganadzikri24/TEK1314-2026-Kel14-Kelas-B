# Deklarasi Tech Stack & Replikasi Sistem (Target Node) – Kelompok 14

**Proyek IoT:** PiRoTech (*Sistem Monitoring, Analisis, dan Kendali Reaktor Pirolisis Sampah Plastik Berbasis IoT & Cloud Web*)  
**Lokasi Implementasi Asli:** Fasilitas Pengolahan Sampah Kelurahan Mulyaharja, Kota Bogor (Sekolah Vokasi IPB University)

---

## 1. Prinsip Isolasi Sistem Produksi vs Simulasi Lab

Sesuai dengan ketentuan *Rules of Engagement (RoE)* pada Panduan PBL TEK1314:

1. **Sistem Produksi Asli Tidak Disentuh:** Seluruh pengujian keamanan, pemindaian (*scanning*), dan simulasi eksploitasi **TIDAK** dilakukan terhadap domain produksi `https://pirotech.id`, `https://monitoring.pirotech.id`, maupun basis data cloud `prikitiw-18dde-default-rtdb.asia-southeast1.firebasedatabase.app`.
2. **Replikasi Penuh pada Target Node VM:** Kelompok 14 membangun replika *tech stack* yang identik di dalam Virtual Machine **Target Node (`192.168.14.5`)** pada segmen jaringan terisolasi `192.168.14.0/24` menggunakan kode sumber aplikasi PiRoTech yang diarahkan ke basis data lokal dan disuplai dengan data telemetri sintetis (*dummy*).

---

## 2. Tabel Pemetaan Tech Stack Asli ke Target Node Replika

| Komponen | Teknologi pada Proyek IoT Asli (PiRoTech Produksi) | Direplikasi sebagai (Target Node VM Lab - `192.168.14.5`) |
| :--- | :--- | :--- |
| **Sistem Operasi Backend** | Cloud Serverless Environment (Node.js 20+ Runtime pada Vercel / Google Cloud) | **Ubuntu Server 22.04 LTS** *(baseline awal Minggu 9; ditingkatkan menjadi **Ubuntu Server 24.04 LTS** pada implementasi operasional)* di dalam Virtual Machine (`192.168.14.5`) yang menjalankan **Node.js v20.x** dan **Nginx Reverse Proxy** |
| **Database / Penyimpanan Data** | **Firebase Realtime Database (NoSQL JSON Tree)** (`prikitiw-18dde-default-rtdb`) & **Firebase Authentication** (JWT + Custom Claims `role` & `username`) | **Firebase Local Emulator Suite** (RTDB Emulator Port `9000` & Auth Emulator Port `9099`) serta replika *state* JSON terpadu di backend `server.js` (`127.0.0.1:3000`) dengan skema node identik (`/sensor_data`, `/batches`, `/log_activity`, `/config`, `/control/buzzer`, `/pirotech/usernames`) berisi data sintetis |
| **Protokol Komunikasi Sensor** | **HTTPS / TLS 1.2 Direct REST API** dari ESP32 Dual-Core FreeRTOS (Core 0 `TaskNetworkCloud` melakukan `POST /sensor_data.json`, `GET /pirotech/config.json`, dan `GET /control/buzzer.json` setiap 2.000 ms) | **HTTP REST API** melalui skrip simulator sensor (`esp32_simulator.py`) yang meniru perilaku ESP32 Core 0: mengirimkan payload JSON telemetri suhu setiap 2 detik serta melakukan polling konfigurasi dan status buzzer ke `http://192.168.14.5` |
| **Dashboard / Monitoring** | **Next.js 16.3.0 (App Router), React 19.2, TypeScript 5, Tailwind CSS v4, Recharts 3.10** pada `monitoring.pirotech.id` dengan *Edge Middleware Routing*, *Watchdog Timer 15 Detik*, serta *Server Route Handlers* | **Aplikasi Web Dashboard & API Replika PiRoTech** (`server.js` pada `127.0.0.1:3000` di balik Nginx `192.168.14.5`) yang menyajikan konsol monitoring suhu *real-time*, kontrol **Silent Buzzer**, serta endpoint REST API internal (`/sensor_data.json`, `/control/buzzer.json`, `/api/auth/*`, `/api/debug/*`) yang sama persis dengan sistem asli |

---

> **Catatan Pembaruan Implementasi Operasional (Pasca-Minggu 9):**  
> 1. Sistem operasi Target/Defender Node (`192.168.14.5`) yang pada deklarasi baseline awal Minggu 9 direncanakan menggunakan **Ubuntu Server 22.04 LTS** telah ditingkatkan menjadi **Ubuntu Server 24.04 LTS** (`Nginx 1.28.3`, `OpenSSH 10.2p1`, `UFW`, dan `Fail2ban` dengan *custom filter* `sshd-session`) pada implementasi operasional Fase 1–3.  
> 2. Layanan backend & replika data lokal dijalankan terpadu melalui **Node.js + Express (`server.js`)** pada alamat loopback `127.0.0.1:3000` di balik Nginx Reverse Proxy untuk menjaga stabilitas dan keterulangan simulasi *Purple Team Loop* (selaras dengan Bab 2.2–2.3 `docs/final/incident_report.pdf`).