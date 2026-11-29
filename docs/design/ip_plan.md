# IP Plan – Kelompok 14 (Proyek IoT PiRoTech)

**Subnet Kelompok:** `192.168.14.0/24`  
**Mode Jaringan:** Host-only / Internal Network (Isolated Lab)  
**Topik Sistem IoT:** PiRoTech (*Sistem Monitoring, Analisis, dan Kendali Reaktor Pirolisis Sampah Plastik Berbasis IoT & Cloud Web*)

![Topologi Jaringan Kelompok 14](./topology.jpg)

---

## 1. Tabel Alokasi IP & Spesifikasi Node

| Hostname | IP Address | OS Awal (Minggu 4) | OS Replika PiRoTech (Fase 1–2) | Keterangan Peran dalam Simulasi SOC |
| :--- | :--- | :--- | :--- | :--- |
| **Target Server (Korban)** | `192.168.14.5/24` | Metasploitable 2 | **Ubuntu Server 24.04 LTS** *(Replika Backend PiRoTech)* | Menjalankan replika tech stack PiRoTech: **Nginx 1.28.3**, backend **Node.js + Express (`server.js`)** di `127.0.0.1:3000` (replika Next.js & Firebase RTDB/Auth), OpenSSH `10.2p1` (port `2222`), UFW, dan Fail2ban dengan data telemetri sintetis |
| **Attacker Node** | `192.168.14.100/24` | Kali Linux | **CyberOps Workstation VM** *(Kali Linux pada rancangan awal)* | Digunakan Red Team untuk *reconnaissance* (Nmap `7.80`), eksploitasi endpoint API (`cURL`), *brute-force* SSH, akuisisi `.pcap` (`tcpdump`/Wireshark), & pengiriman log ke SIEM |
| **Monitoring Node** | `192.168.14.50/24` | Security Onion | **Security Onion** (*Import Mode* — SIEM & NIDS) | Memantau seluruh trafik di segmen `192.168.14.0/24` melalui korelasi **Zeek/Bro**, **Snort NIDS**, Syslog Nginx (`514/udp`), Elasticsearch, Kibana, dan Squert |

> *Catatan Evolusi Implementasi: Rancangan awal Minggu 4 (Metasploitable 2) dan baseline awal Minggu 9 (Ubuntu Server 22.04 LTS) telah ditingkatkan secara operasional pada Fase 1–3 menjadi **Ubuntu Server 24.04 LTS** (selaras dengan gambar topologi [`topology.jpg`](./topology.jpg) serta Bab 2.2 `docs/final/incident_report.pdf`).*

---

## 2. Daftar Port, Service, & Potensi Celah Keamanan pada Target Node (`192.168.14.5`)

Pemetaan port di bawah ini menggabungkan hasil riset celah layanan dasar pada Minggu ke-4 dengan layanan spesifik dari arsitektur **PiRoTech**:

| Port | Service / Komponen PiRoTech | Status Awal (Sebelum Hardening) | Status Setelah Hardening (UFW) | Potensi Celah Keamanan (Hasil Riset Red Team & Blue Team) |
| :-: | :--- | :--- | :--- | :--- |
| `80` | **HTTP (Nginx Reverse Proxy `1.28.3`)** | Terbuka | **Terbuka (Rate-Limited, Body Limit, Auth Guard)** | Trafik dikirim tanpa enkripsi (HTTP), sehingga payload JSON telemetri sensor (`temperature_c`), polling `/control/buzzer.json`, maupun header autentikasi rawan disadap (*sniffing* / *MITM*) di jaringan lokal. |
| `443` | **HTTPS (TLS 1.2/1.3 — Produksi)** | Opsional (Rancangan Produksi) | **Ditutup di Lab Offline** *(Rekomendasi Produksi)* | Pada komunikasi IoT ESP32 (`WiFiClientSecure`) di sistem produksi tetap rawan disalahgunakan lewat sertifikat palsu (*self-signed*) atau serangan *Man-in-the-Middle* jika validasi sertifikat / *CA pinning* diabaikan. |
| `22` | **SSH (OpenSSH Server Default)** | Terbuka (Port `22`) | **Filtered (UFW) & Dipindah ke Port `2222` (SSH Key Only + Fail2Ban)** | Port default `22` dengan autentikasi password dan izin `PermitRootLogin` bawaan sangat rentan terhadap pemindaian otomatis, *brute-force*, & *dictionary attack*. |
| `2222` | **SSH (OpenSSH `10.2p1` Kustom)** | Belum aktif | **Terbuka (RSA 4096-bit Only + Fail2Ban `maxretry=3`)** | Layanan administratif pengganti port `22`; risiko *brute-force* terarah pasca-*port scan* dimitigasi melalui penonaktifan login `root`/password serta pemblokiran otomatis Fail2ban (`pirotech-ssh`). |
| `3000` | **Backend Node.js/Express (`server.js` — Replika Next.js & RTDB)** | Terbuka ke publik (`0.0.0.0`) | **Filtered (UFW) & Hanya `127.0.0.1` via Nginx** | Eksposur langsung ke server aplikasi internal; memiliki celah *Information Disclosure* pada `/api/debug/env`, *Unrestricted Resource Consumption* pada `/api/auth/lookup` & `/sensor_data.json`, serta manipulasi aktuator `/control/buzzer.json` tanpa otorisasi. |
| `9000` | **Firebase RTDB Emulator (Konsep Minggu 9)** | Konsep Publik (Rancangan) | **Ditutup (UFW) / Digantikan State JSON `server.js`** | Menggantikan fungsi database relasional; aturan awal `firebase.rules.json` (`.write: true`) memungkinkan penyuntikan suhu palsu (*Fake Overheat*) atau manipulasi status `/control/buzzer.json`. |
| `9099` | **Firebase Auth Emulator (Konsep Minggu 9)** | Konsep Publik (Rancangan) | **Ditutup (UFW) / Diwakili Validasi Gateway & Token** | Mengelola token JWT dan Custom Claims (`role: admin \| operator`); jika terekspos langsung tanpa firewall, rawan terhadap pembuatan akun ilegal atau manipulasi token otorisasi. |
| `21` / `23` | **FTP & Telnet (Layanan Legacy)** | Terbuka (di baseline awal) | **Dinonaktifkan Permanen** | Layanan *legacy* yang tidak dibutuhkan oleh sistem PiRoTech; mengirimkan kredensial dalam bentuk *plaintext* dan memperluas *attack surface* server. |
