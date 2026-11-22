# 🛡️ PBL Keamanan Siber (TEK1314) - Kelompok 14
## Proyek: Keamanan Sistem Monitoring IoT PiRoTech (Smart Plastic Pyrolysis)

Repositori ini memuat dokumentasi, konfigurasi infrastruktur, skrip pengujian keamanan (*Red Team*), dan matriks pengerasan (*Blue Team Hardening*) untuk sistem telemetri serta kontrol reaktor pirolisis plastik cerdas **PiRoTech**.

---

## 📌 Ringkasan Skenario Proyek
Proyek ini mensimulasikan lingkungan keamanan siber terpadu pada jaringan lab tertutup (*isolated environment*) untuk mengamankan ekosistem Internet of Things (IoT) berbasis telemetri reaktor pirolisis dari ancaman akses tidak sah (*brute-force* & *root login*), modifikasi status aktuator (*unauthorized tampering*), kebocoran kredensial, dan serangan penolakan layanan (*Application DoS* & *payload flooding*).

### 🖥️ Entitas & Arsitektur Jaringan (Subnet `192.168.14.0/24`)

| Entitas | Peran | Alamat IP | Deskripsi Sistem & Peran |
| :--- | :--- | :--- | :--- |
| **Defender Node** | Target / Gateway | `192.168.14.5` | **Ubuntu Server 24.04 LTS** yang menjalankan Nginx Reverse Proxy, backend API Node.js/Express (`server.js` di port internal `3000`), OpenSSH (port `2222`), UFW, dan Fail2ban. Adapter NAT dimatikan untuk isolasi penuh. |
| **Attacker Node** | Red Team | `192.168.14.100` | **CyberOps Lab Workstation** yang digunakan untuk melakukan *reconnaissance* (Nmap), uji *brute-force* SSH, *endpoint fuzzing*, *rate limit abuse*, *payload flooding*, serta *actuator tampering*. |
| **Monitoring Node** | Blue Team / SIEM | `192.168.14.50` | **Security Onion (Zeek, Suricata, Wazuh/Kibana)** untuk mendeteksi anomali lalu lintas HTTP, inspeksi paket, dan analisis log audit terpusat. |
| **IoT Node** | Edge Device Simulator | *Localhost/Host* | Simulator Python ESP32 yang mengirimkan metrik suhu (100°C–200°C) dan tekanan reaktor secara berkala via HTTP/JSON. |

---

## 🛠️ Pemetaan Tumpukan Teknologi (Tech Stack)

- **Edge IoT Simulator**: Skrip Python (`esp32_simulator.py`) mengemulasikan mikrokontroler ESP32 mengirim data telemetri pirolisis plastik ke endpoint gateway.
- **API Gateway & Reverse Proxy**: **Nginx 1.28.x** (validasi header, masking banner, rate-limiting, pembatasan ukuran payload, pemblokiran rute terlarang, dan *custom audit logging*).
- **System & Network Security**: **OpenSSH** (Key-based Auth RSA 4096-bit, Custom Port `2222`), **UFW Firewall** (*whitelist policy*), dan **Fail2ban** (*custom filter* `sshd-session` untuk Ubuntu 24.04).
- **Application Backend**: **Node.js + Express** (port internal `3000`) yang memproses logika autentikasi, status aktuator buzzer, dan integrasi data dengan kredensial terisolasi di `.env`.
- **Database & Cloud Storage**: Replika lokal **Firebase Realtime Database (RTDB)** untuk sinkronisasi telemetri ke antarmuka Web dan Mobile (Android) Client.
- **Testing & Exploitation Tools**: cURL, Python Requests, Nmap, dan Wfuzz dari VM CyberOps.

---

## 🚀 Progres Fase 1: Implementasi Kontrol Hardening (Blue Team)

Seluruh kontrol keamanan pada **Kategori A (Access & Authentication)**, **Kategori B (Service & Attack Surface)**, dan **Kategori C (Data & Application)** telah diterapkan pada Ubuntu Server (`192.168.14.5`) serta divalidasi melalui pengujian *Before vs After* dari Attacker VM (`192.168.14.100`):

### A. Access & Authentication
| No | Kontrol Keamanan | Celah Sebelum Hardening (*Before*) | Hasil Setelah Hardening (*After*) | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Disable Root Login** | `#PermitRootLogin` masih default, berisiko dieksploitasi langsung. | `PermitRootLogin no` aktif; percobaan login `root` ditolak **`Permission denied (publickey)`**. | ✅ **Verified** |
| **2** | **SSH Key-Based Auth** | Autentikasi berbasis password masih diizinkan. | `PubkeyAuthentication yes` & `PasswordAuthentication no` (RSA 4096-bit); login tanpa key ditolak. | ✅ **Verified** |
| **3** | **Custom SSH Port** | Layanan SSH berjalan di port default `22/tcp`. | Dipindah ke port **`2222/tcp`** (`ssh.socket` dimatikan); akses port `22` menghasilkan `Connection refused`. | ✅ **Verified** |
| **4** | **Fail2ban Brute-Force** | Tidak ada pemblokiran otomatis terhadap percobaan login gagal berulang. | Custom filter `pirotech-ssh` (`sshd-session`, `maxretry=3`, `bantime=3600`); IP `192.168.14.100` otomatis ter-ban (**`Currently banned: 1`**). | ✅ **Verified** |
| **5** | **MFA Dashboard** | — | **N/A** (*Replika lab berjalan sebagai Headless REST API Gateway tanpa portal login web/SSO*). | ➖ **N/A** |

### B. Service & Attack Surface
| No | Kontrol Keamanan | Celah Sebelum Hardening (*Before*) | Hasil Setelah Hardening (*After*) | Status |
| :---: | :--- | :--- | :--- | :---: |
| **6** | **OS Patch & Update** | Paket sistem operasi belum diperbarui ke patch keamanan terbaru. | Seluruh repositori & paket diperbarui (`sudo apt update && sudo apt upgrade -y`). | ✅ **Verified** |
| **7** | **Service Audit & Isolasi** | Layanan non-esensial aktif & Adapter NAT membuka jalur keluar. | `avahi-daemon` & `cups` dimatikan (`ss -tulpn` bersih); Adapter NAT dimatikan untuk isolasi `192.168.14.0/24`. | ✅ **Verified** |
| **8** | **Default Account Cleanup** | Akun bawaan VirtualBox (`vboxuser`) masih aktif di sistem. | `vboxuser` dihapus permanen (`deluser --remove-home`) dan diganti akun khusus **`admin_pirotech`**. | ✅ **Verified** |
| **9** | **Firewall UFW Whitelist** | Port `22/tcp` & `3000/tcp` berpotensi terekspos tanpa filter. | UFW `default deny incoming`, hanya membuka **`80/tcp`** & **`2222/tcp`**. Nmap *After* (`-Pn`) memastikan port `22` & `3000` berstatus **`filtered`**. | ✅ **Verified** |

### C. Data & Application
| No | Kontrol Keamanan | Celah Sebelum Hardening (*Before*) | Hasil Setelah Hardening (*After*) | Status |
| :---: | :--- | :--- | :--- | :---: |
| **10** | **Secrets & Least Privilege** | Kredensial berisiko *hardcoded* dan hak akses folder terlalu longgar. | Token dipisahkan ke `/var/www/pirotech/.env` (`chmod 600`), folder proyek `chmod 750` (`admin_pirotech:www-data`). | ✅ **Verified** |
| **11** | **Payload Size Limit** | Endpoint menerima ukuran payload tanpa batas (rentan *payload flooding*). | Dibatasi `client_max_body_size 100k;`; uji kirim payload 200KB ditolak **`HTTP 413 Request Entity Too Large`**. | ✅ **Verified** |
| **12** | **Suspicious Logging** | Belum ada pemisahan log audit khusus untuk aktivitas anomali API. | Aktifkan `pirotech_access.log` (`combined`), `pirotech_error.log` (`warn`), & SSH `LogLevel VERBOSE`. | ✅ **Verified** |
| **13** | **Debug Route Blocking** | `/api/debug/env` membocorkan konfigurasi dan variabel sistem (`HTTP 200 OK`). | Akses ditutup total dengan respons eksplisit **`HTTP 403 Forbidden`**. | ✅ **Verified** |
| **14** | **API Rate Limiting** | Endpoint `/api/auth/` rentan serangan *brute-force* / enumerasi tanpa batas. | Dibatasi zona `5r/s` (`burst=5`). Permintaan berlebih langsung ditolak **`HTTP 429 Too Many Requests`**. | ✅ **Verified** |
| **15** | **Actuator Protection** | Penyerang dapat mematikan buzzer reaktor via metode `PUT` (`HTTP 200 OK`). | Metode selain `GET` tanpa token otorisasi ditolak dengan **`HTTP 401 Unauthorized`**. | ✅ **Verified** |
| **16** | **Server Banner Masking** | Header respons membocorkan versi detail (`Server: nginx/1.28.3 (Ubuntu)`). | Versi dan identitas OS disembunyikan menjadi **`Server: nginx`** (`server_tokens off`). | ✅ **Verified** |
| **17** | **HTTP Security Headers** | Header pengaman web standar tidak ditemukan pada respons server. | Terpasang `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `X-XSS-Protection`, dan `Referrer-Policy`. | ✅ **Verified** |

> *Seluruh bukti tangkapan layar beserta perintah konfigurasi lengkap tersusun rapi di [`docs/redteam/README.md`](docs/redteam/README.md) (5 bukti Before) dan [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md) (19 bukti Hardening & After).*

---

## 🎯 Rencana Skenario Serangan Fase 2 (Red Team Attack Plan)

Pada Fase 2, pengujian akan diperdalam melalui tiga skenario utama:
1. **Skenario 1 — Actuator Tampering & Authorization Bypass**: Menguji celah kontrol aktuator keselamatan reaktor pirolisis (buzzer & heater) untuk mensimulasikan sabotase operasional.
2. **Skenario 2 — Application-Layer DoS & Resource Exhaustion**: Melancarkan banjir permintaan (*stress-testing*) pada rute telemetri dan autentikasi untuk memverifikasi keandalan konfigurasi Nginx *burst handling*.
3. **Skenario 3 — API Reconnaissance & Information Disclosure**: Melakukan pemindaian otomatis terhadap endpoint internal, rute pengujian (*staging/debug*), serta analisis kebocoran header.

Rencana detail skenario serangan dapat dilihat pada berkas [`docs/redteam/attack_plan.md`](docs/redteam/attack_plan.md).

---

## 📂 Struktur Repositori

```text
├── README.md                              # Dokumentasi utama proyek (Ringkasan Fase 1 & 2)
├── Presentasi_Progress_PBL_Fase1.pdf      # Slide deck presentasi Progress Fase 1 (PDF)
└── docs/
    ├── design/
    │   ├── topology.png                   # Diagram arsitektur & topologi jaringan lab
    │   └── ip_plan.md                     # Skema alokasi IP address dan subnetting
    ├── redteam/
    │   ├── README.md                      # Laporan bukti kerentanan (01-05 Before) + perintah uji
    │   ├── attack_plan.md                 # Rencana skenario pengujian serangan Fase 2
    │   └── evidence/                      # 5 screenshot bukti celah kerentanan (Before)
    └── blueteam/
        ├── hardening_checklist.md         # Checklist validasi A, B, C + 19 bukti lengkap (After)
        ├── configs/                       # Salinan konfigurasi asli (SSH, Fail2ban, Nginx)
        │   ├── sshd_config_hardened.txt
        │   ├── jail_sshd_pirotech.conf
        │   ├── filter_pirotech_ssh.conf
        │   └── nginx_pirotech.conf
        └── evidence/                      # 19 screenshot bukti implementasi hardening (01-19)
```