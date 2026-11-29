# 🛡️ PBL Keamanan Siber (TEK1314) - Kelompok 14

## Proyek: Keamanan Sistem Monitoring IoT PiRoTech (Smart Plastic Pyrolysis)

Repositori ini memuat dokumentasi, konfigurasi infrastruktur, skrip pengujian keamanan (*Red Team*), dan matriks pengerasan (*Blue Team Hardening*) untuk sistem telemetri serta kontrol reaktor pirolisis plastik cerdas **PiRoTech**.

---

## 📌 Ringkasan Skenario Proyek

Proyek ini mensimulasikan lingkungan keamanan siber terpadu pada jaringan lab tertutup (*isolated environment*) untuk mengamankan ekosistem Internet of Things (IoT) berbasis telemetri reaktor pirolisis dari ancaman akses tidak sah (*brute-force* & *root login*), modifikasi status aktuator (*unauthorized tampering*), kebocoran kredensial, dan serangan penolakan layanan (*Application DoS* & *payload flooding*).

### 🖥️ Entitas & Arsitektur Jaringan (Subnet `192.168.14.0/24`)

| Entitas | Peran | Alamat IP | Deskripsi Sistem & Peran |
| :--- | :--- | :--- | :--- |
| **Defender Node** | Target / Gateway | `192.168.14.5` | **Ubuntu Server 24.04 LTS** yang menjalankan **Nginx Reverse Proxy (`1.28.3`)**, backend API **Node.js/Express (`server.js` di loopback `127.0.0.1:3000`)**, **OpenSSH (`10.2p1`, port `2222`)**, UFW, dan Fail2ban. Adapter NAT dimatikan untuk isolasi penuh. |
| **Attacker Node** | Red Team | `192.168.14.100` | **CyberOps Lab Workstation** (`enp0s3`) yang digunakan untuk melakukan *reconnaissance* (Nmap `7.80`), pengujian kebocoran debug (`/api/debug/env`), uji *brute-force* SSH, *rate limit abuse*, *payload flooding*, *actuator tampering*, serta akuisisi `.pcap` (`tcpdump`/Wireshark). |
| **Monitoring Node** | Blue Team / SIEM | `192.168.14.50` | **Security Onion (Zeek/Bro, Snort NIDS, Elasticsearch, Kibana, Squert — *Import Mode*)** untuk mendeteksi anomali lalu lintas HTTP, inspeksi paket, korelasi alert intrusi, dan analisis log audit terpusat. |
| **IoT Node** | Edge Device Simulator | *Localhost/Host* | Simulator Python (`esp32_simulator.py`) yang mengirimkan metrik suhu (`100°C–200°C`) dan tekanan reaktor secara berkala via HTTP/JSON. |

---

## 🛠️ Pemetaan Tumpukan Teknologi (Tech Stack)

- **Edge IoT Simulator**: Skrip Python (`esp32_simulator.py`) mengemulasikan mikrokontroler ESP32 mengirim data telemetri pirolisis plastik ke endpoint gateway.
- **API Gateway & Reverse Proxy**: **Nginx 1.28.3** (validasi header, masking banner, rate-limiting, pembatasan ukuran payload, pemblokiran rute terlarang, validasi `X-Actuator-Token`, dan *custom audit logging* + Syslog UDP `514`).
- **System & Network Security**: **OpenSSH `10.2p1`** (Key-based Auth RSA 4096-bit, Custom Port `2222`), **UFW Firewall** (*whitelist policy*), dan **Fail2ban** (*custom filter* `pirotech-ssh` untuk `sshd-session` Ubuntu 24.04).
- **Application Backend**: **Node.js + Express (`server.js`)** pada loopback `127.0.0.1:3000` yang memproses logika autentikasi, status aktuator **`Silent Buzzer`** (`ENFORCE_ACTUATOR_TOKEN=true`), dan integrasi data dengan kredensial terisolasi di `.env` (`chmod 600`).
- **Database & Cloud Storage**: Replika lokal **JSON / Firebase Realtime Database (RTDB)** (*state* JSON pada `server.js` dan rancangan skema emulator RTDB/Auth) untuk sinkronisasi telemetri ke antarmuka Web Dashboard.
- **Testing & Exploitation Tools**: `cURL` (`7.81.0`), Python, `Nmap` (`7.80`), OpenSSH client, `tcpdump`, dan Wireshark dari CyberOps VM.

---

## 🚀 Progres Fase 1: Implementasi Kontrol Hardening (Blue Team)

Seluruh **17 sub-kontrol keamanan terverifikasi** (`16 Verified + 1 N/A` untuk MFA Dashboard, selaras dengan **Tabel 3.1–3.3 `docs/final/incident_report.pdf`**) pada **Kategori A (Access & Authentication)**, **Kategori B (Service & Attack Surface)**, dan **Kategori C (Data & Application)** telah diterapkan pada Ubuntu Server (`192.168.14.5`) serta divalidasi melalui pengujian *Before vs After* dari Attacker VM (`192.168.14.100`). Ke-17 sub-kontrol tersebut merupakan penjabaran rinci dari **13 poin kelompok kontrol** (`12 Selesai + 1 N/A`) pada [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md):

### A. Access & Authentication

| No | Kontrol Keamanan | Celah Sebelum Hardening (*Before*) | Hasil Setelah Hardening (*After*) | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Disable Root Login** | `#PermitRootLogin` masih default, berisiko dieksploitasi langsung. | `PermitRootLogin no` aktif; percobaan login `root` ditolak **`Permission denied (publickey)`**. | ✅ **Verified** |
| **2** | **SSH Key-Based Auth** | Autentikasi berbasis password masih diizinkan. | `PubkeyAuthentication yes` & `PasswordAuthentication no` (RSA 4096-bit); login tanpa key ditolak. | ✅ **Verified** |
| **3** | **Custom SSH Port** | Layanan SSH berjalan di port default `22/tcp`. | Dipindah ke port **`2222/tcp`** (`ssh.socket` dimatikan); akses port `22` menghasilkan `Connection refused`. | ✅ **Verified** |
| **4** | **Fail2ban Brute-Force** | Tidak ada pemblokiran otomatis terhadap percobaan login gagal berulang. | Custom filter `pirotech-ssh` (`sshd-session`, `maxretry=3`, `bantime=3600` baseline / `600` saat demo Fase 2); IP `192.168.14.100` otomatis ter-ban (**`Currently banned: 1`**). | ✅ **Verified** |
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
| **11** | **Payload Size Limit** | Endpoint menerima ukuran payload tanpa batas (rentan *payload flooding*). | Dibatasi `client_max_body_size 100k;` *(diperketat `10k` pada profil aman Fase 2)*; uji kirim payload 200KB ditolak **`HTTP 413 Request Entity Too Large`**. | ✅ **Verified** |
| **12** | **Suspicious Logging** | Belum ada pemisahan log audit khusus untuk aktivitas anomali API. | Aktifkan `pirotech_access.log` (`combined`), `pirotech_error.log` (`warn`), penerusan Syslog UDP `514` ke SIEM, & SSH `LogLevel VERBOSE`. | ✅ **Verified** |
| **13** | **Debug Route Blocking** | `/api/debug/env` membocorkan konfigurasi dan variabel sistem (`HTTP 200 OK`). | Akses ditutup total dengan respons eksplisit **`HTTP 403 Forbidden`**. | ✅ **Verified** |
| **14** | **API Rate Limiting** | Endpoint `/api/auth/` rentan serangan *brute-force* / enumerasi tanpa batas. | Dibatasi zona `5r/s` (`burst=5`). Permintaan berlebih langsung ditolak **`HTTP 429 Too Many Requests`**. | ✅ **Verified** |
| **15** | **Actuator Protection** | Penyerang dapat mematikan buzzer reaktor via metode `PUT` tanpa token (`HTTP 200 OK`). | Penolakan metode mutasi `PUT` pada `/control/buzzer.json` tanpa header autentikasi sah `X-Actuator-Token` (**`HTTP 401 Unauthorized`**) pada Nginx (`pirotech_nginx_safe.conf`), diperkuat dengan `ENFORCE_ACTUATOR_TOKEN=true` pada backend Node.js (`server.js`). | ✅ **Verified** |
| **16** | **Server Banner Masking** | Header respons membocorkan versi detail (`Server: nginx/1.28.3 (Ubuntu)`). | Versi dan identitas OS disembunyikan menjadi **`Server: nginx`** (`server_tokens off` pada baseline Fase 1). | ✅ **Verified** |
| **17** | **HTTP Security Headers** | Header pengaman web standar tidak ditemukan pada respons server. | Terpasang `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `X-XSS-Protection`, dan `Referrer-Policy`. | ✅ **Verified** |

> *Catatan Pemetaan & Bukti: Ke-17 sub-kontrol di atas (`16 Verified + 1 N/A`) merupakan penguraian dari **13 poin kelompok kontrol** di [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md) (di mana kelompok "Validasi input & proteksi API Gateway" mencakup 6 sub-kontrol API/Nginx). Seluruh bukti tangkapan layar beserta perintah lengkap tersusun di [`docs/redteam/vulnerability_report.md`](docs/redteam/vulnerability_report.md) (5 bukti Before) dan [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md) (19 bukti Hardening & After).*

---

## 🎯 Rencana Skenario Serangan Fase 2 (Red Team Attack Plan)

Pada Fase 2, pengujian diperdalam melalui tiga skenario utama:

1. **Skenario 1 — Actuator Tampering & Authorization Bypass**: Menguji celah kontrol aktuator keselamatan reaktor pirolisis (**`Silent Buzzer (/control/buzzer.json)`**) untuk mensimulasikan sabotase operasional.
2. **Skenario 2 — Application-Layer DoS & Resource Exhaustion**: Melancarkan banjir permintaan (*stress-testing* 15× request ke `/api/auth/lookup`) dan pengiriman payload berukuran besar (`200 KB` ke `/sensor_data.json`) untuk memverifikasi keandalan konfigurasi *rate-limit* dan *body limit* Nginx.
3. **Skenario 3 — API Reconnaissance, Debug Leak & SSH Brute-Force**: Melakukan pemindaian Nmap pada port `22,80,2222,3000`, pengujian kebocoran endpoint `/api/debug/env`, serta uji *brute-force* SSH pada port `2222` (selaras dengan Bab 4.4 `docs/final/incident_report.pdf`).

Rencana detail skenario serangan dapat dilihat pada berkas [`docs/redteam/attack_plan.md`](docs/redteam/attack_plan.md).

---

## 🔄 Progres Fase 2: Eksekusi Purple Team Loop & Forensik SIEM (Minggu 9–13)

Seluruh siklus **Purple Team Loop** (*Attack Execution $\rightarrow$ Security Onion SIEM/NIDS Detection $\rightarrow$ Containment & Remediation $\rightarrow$ Post-Mitigation Verification*) untuk ketiga skenario telah dieksekusi, direkam, dan divalidasi melalui korelasi log **Nginx Syslog**, **Zeek/Bro HTTP**, dan **Alert NIDS Snort** di Kibana (`192.168.14.50`):

| No | Skenario & Tahapan Purple Team Loop | Hasil Eksekusi & Indikator Forensik | Bukti Dokumentasi | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **S1 — Eksploitasi Awal (*Before Remediation*)** | Permintaan `PUT /control/buzzer.json` tanpa token berhasil (`HTTP/1.1 200 OK`), tombol **Silent Buzzer** berubah merah **`SILENT`**. | `pt_01_s1_attack_success.png` | ✅ **Verified** |
| **2** | **S1 — Deteksi Eksploitasi di Security Onion** | Kibana mencatat transaksi `PUT /control/buzzer.json` (`status_code: 200`) dari `192.168.14.100` ke `192.168.14.5`. | `pt_02_s1_so_detection.png` | ✅ **Verified** |
| **3** | **S1 — Mitigasi & Verifikasi Blokir (*After Remediation*)** | Validasi `X-Actuator-Token` aktif; serangan ulang `PUT` ditolak **`HTTP/1.1 401 Unauthorized`** dan buzzer tetap hijau **`AKTIF`**. | `pt_03_s1_verified_blocked.png` | ✅ **Verified** |
| **4** | **S1 — Deteksi Penolakan `401` di Security Onion** | Kibana mencatat upaya manipulasi terblokir `PUT /control/buzzer.json` dengan `status_code: 401` (`Unauthorized`). | `pt_04_s1_so_blocked_detection.png` | ✅ **Verified** |
| **5** | **S2 — Uji Rate Limiting & Payload Flooding (`200KB`)** | Banjir 15x request ditahan menjadi **`HTTP 429 Too Many Requests`** dan payload `200KB` ditolak **`HTTP/1.1 413 Request Entity Too Large`**. | `pt_05_s2_dos_flood_blocked.png` | ✅ **Verified** |
| **6** | **S2 — Deteksi Anomali DoS di Security Onion** | Query `"429" OR "413"` di Kibana menampilkan `18 hits` lonjakan anomali trafik dari `192.168.14.100`. | `pt_06_s2_so_dos_detection.png` | ✅ **Verified** |
| **7** | **S3 — Port Scanning, Debug Leak & SSH Brute-Force** | Nmap memastikan port `22` & `3000` berstatus **`filtered`**, `/api/debug/env` ditolak **`HTTP 403 Forbidden`**, dan brute-force SSH `2222` diblokir Fail2ban. | `pt_07_s3_recon_bruteforce_blocked.png` | ✅ **Verified** |
| **8** | **S3 — Deteksi `403` & Alert NIDS Snort di Kibana** | Kibana menampilkan korelasi Nginx `403`, Zeek HTTP log, serta alert NIDS Snort **`GPL WEB_SERVER 403 Forbidden`** (`sid: 2101201`). | `pt_08_s3_so_403_detection.png` | ✅ **Verified** |

### Checklist Kesiapan Otomatisasi & Live Demo

- [x] **Pipeline Auto-Ingest Security Onion (`~/auto_onion.sh` & `~/auto_test.sh`)**: Otomatisasi perekaman `tcpdump` (dengan `ethtool tx/rx off`) dan impor `.pcap` ke Elasticsearch/Kibana tanpa intervensi manual.
- [x] **Skrip Reset & Mitigasi Cepat Ubuntu Server (`~/mode_serang.sh` & `~/mode_kebal.sh`)**: Perpindahan instan antara profil konfigurasi rentan dan profil aman (`nginx` + `node.js`).
- [x] **Skrip Eksekusi 3 Skenario Demo (`~/demo_s1.sh`, `~/demo_s2.sh`, `~/demo_s3.sh`)**: Pintasan eksekusi satu baris untuk kebutuhan *live demo* di kelas.

> *Catatan kronologi lengkap, konfigurasi pertahanan, 8 bukti tangkapan layar terstruktur, dan log penyelesaian kendala (*troubleshooting*) tersedia di [`docs/purple-team-log.md`](docs/purple-team-log.md), sedangkan panduan teknis skrip dan langkah presentasi live demo tersedia di [`docs/live_demo_guide.md`](docs/live_demo_guide.md).*

---

## 📦 Kelengkapan Artefak Final Fase 3 (Minggu 14–15)

| Artefak Final | Lokasi / Tautan | Keterangan | Status |
| :--- | :--- | :--- | :---: |
| **Purple Team Loop Log & Evidence** | [`docs/purple-team-log.md`](docs/purple-team-log.md) | Dokumentasi teknis lengkap Minggu 9–13 beserta 8 bukti tangkapan layar (`pt_01`–`pt_08`). | ✅ **Selesai** |
| **Panduan Skrip & Live Demo** | [`docs/live_demo_guide.md`](docs/live_demo_guide.md) | Dokumentasi fungsi skrip otomatisasi VM dan alur eksekusi *live demo* saat presentasi. | ✅ **Selesai** |
| **Incident Report Final (PDF)** | [`docs/final/incident_report.pdf`](docs/final/incident_report.pdf) | Laporan insiden & forensik digital terstruktur berstandar **NIST SP 800-61r2 & SP 800-86** (28 halaman). | ✅ **Selesai** |
| **Video Demo Purple Team Loop** | [`docs/final/video_demo.mp4`](docs/final/video_demo.mp4) *(atau tautan Google Drive / YouTube Unlisted)* | Rekaman demonstrasi utuh siklus serangan, deteksi Security Onion, mitigasi, dan verifikasi (5–8 menit). | ⏳ **Dalam Penyusunan** |
| **Slide Presentasi Final (PDF & PPTX)** | [`docs/presentation-final/slides.pdf`](docs/presentation-final/slides.pdf) & [`slides.pptx`](docs/presentation-final/slides.pptx) | Slide deck ringkasan proyek Fase 1–3 untuk sesi presentasi final (12 slide). | ✅ **Selesai** |

---

## 📂 Struktur Repositori

```text
├── README.md                                          # Dokumentasi utama proyek (Ringkasan Fase 1, 2 & 3)
└── docs/
    ├── design/
    │   ├── topology.jpg                               # Diagram arsitektur & topologi jaringan lab terisolasi
    │   └── ip_plan.md                                 # Skema alokasi IP address, port, dan evolusi OS node
    ├── presentation-minggu9/
    │   ├── tech_stack_declaration.md                  # Deklarasi resmi pemetaan tech stack & catatan upgrade OS
    │   └── Kelompok 14 PPT.pdf                        # Slide deck presentasi progress Minggu 9
    ├── redteam/
    │   ├── vulnerability_report.md                    # Laporan bukti kerentanan (01-05 Before) + perintah uji
    │   ├── attack_plan.md                             # Rencana skenario pengujian serangan Fase 2 (ATK-01 s.d. ATK-03)
    │   └── evidence/                                  # 5 screenshot bukti celah kerentanan (Before)
    ├── blueteam/
    │   ├── hardening_checklist.md                     # Checklist 13 kelompok kontrol (17 sub-kontrol) + 19 bukti lengkap
    │   ├── configs/                                   # Salinan konfigurasi asli (SSH, Fail2ban, Nginx)
    │   │   ├── sshd_config_hardened.txt
    │   │   ├── jail_sshd_pirotech.conf
    │   │   ├── filter_pirotech_ssh.conf
    │   │   └── nginx_pirotech.conf
    │   └── evidence/                                  # 19 screenshot bukti implementasi hardening (01-19)
    ├── purple-team-log.md                             # Dokumentasi Purple Team Loop (Minggu 9-13) + troubleshooting
    ├── live_demo_guide.md                             # Dokumentasi skrip otomatisasi VM & panduan Live Demo
    ├── purple-team-evidence/                          # 8 screenshot bukti Purple Team Loop (pt_01 s.d. pt_08 .png)
    │   ├── pt_01_s1_attack_success.png
    │   ├── pt_02_s1_so_detection.png
    │   ├── pt_03_s1_verified_blocked.png
    │   ├── pt_04_s1_so_blocked_detection.png
    │   ├── pt_05_s2_dos_flood_blocked.png
    │   ├── pt_06_s2_so_dos_detection.png
    │   ├── pt_07_s3_recon_bruteforce_blocked.png
    │   └── pt_08_s3_so_403_detection.png
    ├── final/
    │   ├── incident_report.pdf                        # Incident Report final NIST SP 800-61r2 & SP 800-86 (PDF)
    │   └── video_demo.mp4                             # (Rencana) Video demo Purple Team Loop / tautan di README
    └── presentation-final/
        ├── slides.pdf                                 # Slide presentasi final Fase 3 (PDF, 12 slide)
        └── slides.pptx                                # Berkas sumber presentasi final Fase 3 (PPTX)
```
