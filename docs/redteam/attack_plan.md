# Rencana Skenario Serangan (Attack Plan) - Fase 2
**Mata Kuliah:** TEK1314 Keamanan Siber Terapan  
**Proyek:** PiRoTech IoT Security Hardening  
**Kelompok:** Kelompok 14  
**Target:** Ubuntu Server 24.04 LTS (`192.168.14.5`)  
**Penyerang:** CyberOps Workstation VM (`192.168.14.100`)  
**Monitoring:** Security Onion VM (`192.168.14.50`)

---

## 1. Ringkasan Eksekutif
Rencana serangan Fase 2 bertujuan untuk mengevaluasi ketahanan berlapis dari ekosistem PiRoTech IoT (*smart pyrolysis reactor*) setelah penerapan kontrol defensif Fase 1. Pengujian difokuskan pada tiga vektor utama: manipulasi kendali aktuator keselamatan (`Silent Buzzer`), degradasi ketersediaan layanan (*availability* via HTTP Flood & Payload Flooding), serta pengintaian perimeter, kebocoran endpoint debug, dan *brute-force* SSH.

---

## 2. Matriks Pemetaan Skenario Serangan

| ID Skenario | Nama Skenario | Vektor Serangan / Cek OWASP | Target Endpoint | Dampak Operasional |
| :--- | :--- | :--- | :--- | :--- |
| **ATK-01** | BOLA & Unauthorized Actuator Tampering | OWASP API1: Broken Object Level Authorization | `/control/buzzer.json` | Mematikan alarm darurat reaktor (`Silent Buzzer`) saat panas berlebih |
| **ATK-02** | Application DoS & Payload Flooding | OWASP API4: Unrestricted Resource Consumption | `/api/auth/lookup` & `/sensor_data.json` | Kelelahan sumber daya backend & terputusnya penyerapan data telemetri suhu |
| **ATK-03** | API Reconnaissance, Debug Leak & SSH Brute-Force | OWASP API2: Broken Authentication & Security Misconfiguration | Port `22,80,2222,3000`, `/api/debug/env`, & SSH `2222` | Pemetaan port internal, kebocoran kredensial `.env`, & percobaan kompromi akses `root` |

---

## 3. Rincian Teknis Skenario Serangan

### Skenario 1: BOLA & Unauthorized Actuator Tampering (ATK-01)
* **Deskripsi:** Penyerang berusaha mengubah status aktuator keselamatan **`Silent Buzzer (/control/buzzer.json)`** pada reaktor pirolisis tanpa menyediakan header token otorisasi yang sah (`X-Actuator-Token`).
* **Metodologi Pengujian:**
  1. Penyerang mengirimkan *request* HTTP dengan metode `PUT` yang membawa payload boolean `false` langsung ke endpoint kendali `/control/buzzer.json` tanpa header autentikasi.
  2. Melakukan variasi pengujian dengan token palsu atau tidak sah pada header `X-Actuator-Token`.
* **Perintah Uji (Proof of Concept):**
  ```bash
  # Uji injeksi status tanpa header token
  curl -i -X PUT -H "Content-Type: application/json" -d 'false' http://192.168.14.5/control/buzzer.json

  # Uji dengan token palsu
  curl -i -X PUT -H "Content-Type: application/json" -H "X-Actuator-Token: invalid_secret_123" -d 'false' http://192.168.14.5/control/buzzer.json
  ```
* **Kriteria Keberhasilan Defensif:** Nginx (`pirotech_nginx_safe.conf`) dan backend Node.js (`ENFORCE_ACTUATOR_TOKEN=true`) menolak permintaan mutasi `PUT` tanpa token sah dengan kode **`HTTP/1.1 401 Unauthorized`**, sementara status **`Silent Buzzer`** tetap hijau **`AKTIF`** (`true`).

---

### Skenario 2: Application DoS (HTTP Flood) & Payload Flooding (ATK-02)
* **Deskripsi:** Penyerang mengirimkan lonjakan (*burst*) permintaan HTTP secara beruntun serta unggahan *payload* berukuran besar (`200 KB`, melampaui batas wajar telemetri ESP32) untuk melumpuhkan ketersediaan backend Node.js.
* **Metodologi Pengujian:**
  1. Menjalankan *HTTP Flood* sebanyak 15 permintaan beruntun ke endpoint autentikasi `/api/auth/lookup`.
  2. Melakukan pengiriman berkas biner *dummy* berukuran `200 KB` (`>100 KB` / `10 KB`) ke endpoint penerima telemetri `/sensor_data.json`.
* **Perintah Uji (Proof of Concept):**
  ```bash
  # Uji burst traffic concurrency (HTTP Flood 15x)
  for i in {1..15}; do curl -s -o /dev/null -w "Request #$i -> HTTP %{http_code}\n" "http://192.168.14.5/api/auth/lookup?username=admin"; done

  # Uji injeksi payload besar (200 KB)
  dd if=/dev/zero of=/tmp/flood_200k.bin bs=1K count=200 2>/dev/null
  curl -i -s -X POST -H "Content-Type: application/json" --data-binary @/tmp/flood_200k.bin http://192.168.14.5/sensor_data.json
  ```
* **Kriteria Keberhasilan Defensif:** Nginx menahan laju *burst* di atas kuota (`rate=5r/s burst=5 nodelay`) dengan status **`HTTP/1.1 429 Too Many Requests`** dan memutus unggahan payload `200 KB` (`client_max_body_size 100k` / `10k`) dengan status **`HTTP/1.1 413 Request Entity Too Large`** tanpa mengganggu kestabilan dashboard dan simulator ESP32.

---

### Skenario 3: API Reconnaissance, Debug Leak & SSH Brute-Force (ATK-03)
* **Deskripsi:** Penyerang menjalankan rantai serangan pengintaian dan pengambilan akses melalui pemindaian port layanan pada Target Node (`22, 80, 2222, 3000`), pengujian kebocoran informasi konfigurasi lingkungan pada endpoint debug (`/api/debug/env`), serta percobaan *brute-force* akses administratif `root` ke layanan OpenSSH port kustom `2222`.
* **Metodologi Pengujian:**
  1. Memindai keterbukaan port dan versi layanan (`22,80,2222,3000`) menggunakan `nmap -Pn -sV`.
  2. Mengakses endpoint diagnostik `/api/debug/env` untuk memeriksa kemungkinan kebocoran kredensial `.env`.
  3. Melakukan 4 kali percobaan login SSH beruntun tanpa kunci RSA ke akun `root` pada port `2222` untuk menguji ketahanan autentikasi OpenSSH dan pemblokiran otomatis Fail2ban.
* **Perintah Uji (Proof of Concept):**
  ```bash
  # 1. Port Scanning & Service Fingerprinting (Nmap)
  nmap -Pn -sV -p 22,80,2222,3000 192.168.14.5

  # 2. Pengujian Kebocoran Endpoint Debug Sensitif
  curl -i -s http://192.168.14.5/api/debug/env | head -n 6

  # 3. Simulasi SSH Brute-Force (4x percobaan tanpa kunci RSA ke port kustom 2222)
  for i in {1..4}; do
    ssh -p 2222 -o StrictHostKeyChecking=no -o PubkeyAuthentication=no -o ConnectTimeout=3 root@192.168.14.5
  done
  ```
* **Kriteria Keberhasilan Defensif:** Firewall UFW memastikan port `22/tcp` dan `3000/tcp` berstatus **`filtered`** (hanya `80/tcp` dan `2222/tcp` yang `open`), akses ke `/api/debug/env` diblokir Nginx dengan **`HTTP/1.1 403 Forbidden`** dan memicu alert **Snort NIDS** (`GPL WEB_SERVER 403 Forbidden`, `sid: 2101201`), serta percobaan login SSH `root` tanpa kunci ditolak **`Permission denied (publickey)`** dan diblokir otomatis oleh *jail* `sshd` Fail2ban (`pirotech-ssh`, `maxretry=3`) pada percobaan ke-4.

---

## 4. Rencana Observasi & Deteksi (Blue Team Interaction)
Selama skenario penyerangan dijalankan dari node `192.168.14.100`, aktivitas jaringan akan direkam dan dianalisis melalui:
1. **Log Web Server & Syslog:** `/var/log/nginx/pirotech_access.log`, `/var/log/nginx/pirotech_error.log`, serta penerusan Syslog (`nginx_pirotech`, UDP port `514`) ke Security Onion.
2. **Packet Capture:** Rekaman `.pcap` (`tcpdump` pada interface `enp0s3` via `~/auto_test.sh` dengan `ethtool tx/rx off`) yang dianalisis di Wireshark pada segmen host-only `192.168.14.0/24`.
3. **Network Security Monitoring (NSM) & SIEM:** Korelasi log **Zeek/Bro** HTTP, Syslog Nginx, dan rule alert berbasis **Snort NIDS** (`sid: 2101201`) di Elasticsearch/Kibana pada Security Onion VM (`192.168.14.50`).
