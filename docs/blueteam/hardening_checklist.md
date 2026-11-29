# Blue Team Hardening Checklist & Documentation — PiRoTech IoT (Kelompok 14)

**Target Sistem:** Ubuntu Server 24.04 LTS (`192.168.14.5/24`)  
**Testing / Audit VM:** CyberOps Workstation (`192.168.14.100/24`)  
**Segmen Jaringan:** VirtualBox Host-Only (`192.168.14.0/24` — Terisolasi penuh, Adapter NAT dimatikan)  
**Status Keseluruhan:** **100% Terpenuhi (Kategori A, B, dan C — 13 Kelompok Kontrol $\equiv$ 17 Sub-Kontrol: 16 Verified + 1 N/A)**

---

## Checklist Validasi Hardening (Kategori A, B, dan C)

| Kategori | Kontrol Keamanan | Detail Implementasi | Status | Bukti (`evidence/`) |
| :--- | :--- | :--- | :---: | :--- |
| **A. Access & Auth** | Nonaktifkan login root langsung | `PermitRootLogin no` di `/etc/ssh/sshd_config` | ✅ Selesai | `06`, `07`, `08` |
| **A. Access & Auth** | SSH Key-based Auth (disable password) | `PubkeyAuthentication yes`, `PasswordAuthentication no`, `PermitEmptyPasswords no` (RSA 4096-bit) | ✅ Selesai | `06`, `07`, `08` |
| **A. Access & Auth** | Ganti port default SSH | Port `22` -> `2222`, nonaktifkan `ssh.socket`, aktifkan `ssh.service` | ✅ Selesai | `06`, `07`, `08` |
| **A. Access & Auth** | Fail2ban / Rate-limit percobaan login | Custom filter `pirotech-ssh` (`sshd-session`), `maxretry = 3`, `bantime = 3600` *(baseline; `600` saat demo Fase 2)* | ✅ Selesai | `09` |
| **A. Access & Auth** | MFA pada dashboard monitoring | *Headless REST API Gateway tanpa portal login web/SSO terpisah* | ➖ N/A | — |
| **B. Service & Surface** | Nonaktifkan service/port tidak terpakai | Audit `ss -tulpn`, matikan `avahi-daemon` & `cups`, matikan Adapter NAT | ✅ Selesai | `01`, `04` |
| **B. Service & Surface** | Firewall UFW Whitelist port perlu saja | `default deny incoming`, whitelist hanya `80/tcp` & `2222/tcp` (`22` & `3000` `filtered`) | ✅ Selesai | `02`, `10`, `11` |
| **B. Service & Surface** | Update & patch OS/paket ke versi aman | `sudo apt update && sudo apt upgrade -y` | ✅ Selesai | `03` |
| **B. Service & Surface** | Hapus akun/kredensial default | Hapus `vboxuser` (`deluser --remove-home`), diganti `admin_pirotech` | ✅ Selesai | `05` |
| **C. Data & App** | Kredensial tidak *hardcoded* (env/secrets) | Pemisahan token rahasia ke `/var/www/pirotech/.env` | ✅ Selesai | `17` |
| **C. Data & App** | Validasi input & proteksi API Gateway | `server_tokens off`, Security Headers, `/api/debug/` (`403`), `/api/auth/` rate-limit (`429`), `/control/buzzer.json` (tolak `PUT` tanpa header sah `X-Actuator-Token` -> `401` + `ENFORCE_ACTUATOR_TOKEN=true` di `server.js`), `client_max_body_size 100k` *(diperketat `10k` di Fase 2)* -> `413` | ✅ Selesai | `12`, `13`, `14`, `15`, `16`, `18` |
| **C. Data & App** | Least privilege pada sistem/aplikasi | Kepemilikan `admin_pirotech:www-data`, folder `chmod 750`, `.env` `chmod 600` *(tanpa RDBMS lokal)* | ✅ Selesai | `17` |
| **C. Data & App** | Logging aktivitas mencurigakan aktif | `pirotech_access.log` (`combined`), `pirotech_error.log` (`warn`), penerusan Syslog UDP `514`, & SSH `LogLevel VERBOSE` | ✅ Selesai | `19` |

> **Pemetaan Jumlah Kontrol (13 Kelompok Kontrol $\leftrightarrow$ 17 Sub-Kontrol pada `incident_report.pdf`):**  
> Ke-**13 poin kelompok kontrol** pada tabel di atas (`12 Selesai + 1 N/A`, dibuktikan oleh 19 tangkapan layar) merupakan pengelompokan tematik dari **17 sub-kontrol keamanan terverifikasi** (`16 Verified + 1 N/A` untuk MFA Dashboard) yang dijabarkan pada `README.md` serta **Tabel 3.1–3.3 `docs/final/incident_report.pdf`**:
> - **Kategori A (5 kelompok $\rightarrow$ 5 sub-kontrol `#1`–`#5`):** `4 Verified` + `1 N/A` (*MFA Dashboard*).
> - **Kategori B (4 kelompok $\rightarrow$ 4 sub-kontrol `#6`–`#9`):** `4 Verified` (*OS Patch & Update*, *Service Audit & Isolasi*, *Default Account Cleanup*, *Firewall UFW Whitelist*).
> - **Kategori C (4 kelompok $\rightarrow$ 8 sub-kontrol `#10`–`#17`):** Kelompok *Kredensial tidak hardcoded* & *Least privilege* dipetakan ke **`#10` Secrets & Least Privilege**; kelompok *Validasi input & proteksi API Gateway* dirinci menjadi 6 sub-kontrol (**`#11` Payload Size Limit**, **`#13` Debug Route Blocking**, **`#14` API Rate Limiting**, **`#15` Actuator Protection**, **`#16` Server Banner Masking**, dan **`#17` HTTP Security Headers**); serta kelompok *Logging aktivitas mencurigakan* dipetakan ke **`#12` Suspicious Logging**.

---

## Tahap 1: Baseline Konektivitas, Audit Surface, Patching & User (Kategori B - Awal)

### 01. Baseline Uji Konektivitas Lab (*Ping Test*)
**Konfigurasi / Perintah (CyberOps VM `192.168.14.100`):**
```bash
ping -c 4 192.168.14.5
```
**Output Screenshot:**
![01 Baseline Ping Test](evidence/01_baseline_ping_test.png)

**Penjelasan:** Memastikan konektivitas awal antara CyberOps VM (`192.168.14.100`) dan Ubuntu Server (`192.168.14.5`) pada segmen jaringan Host-Only `192.168.14.0/24` berjalan normal sebelum firewall diaktifkan.

---

### 02. Pemindaian Port Awal (*Nmap Before*)
**Konfigurasi / Perintah (CyberOps VM `192.168.14.100`):**
```bash
nmap -sV -p 22,80,2222,3000 192.168.14.5
```
**Output Screenshot:**
![02 Nmap Scan Before](evidence/02_nmap_scan_before.png)

**Penjelasan:** Kondisi awal sebelum hardening memperlihatkan port default SSH (`22/tcp`) dan layanan web (`80/tcp`) terbuka langsung tanpa filter firewall.

---

### 03. Pembaruan & Patching Sistem Operasi (*OS Patching*)
**Konfigurasi / Perintah (Ubuntu Server `192.168.14.5`):**
```bash
sudo apt update && sudo apt upgrade -y
```
**Output Screenshot:**
![03 OS Patch Update](evidence/03_os_patch_update.png)

**Penjelasan:** Seluruh repositori dan paket Ubuntu Server 24.04 LTS telah diperbarui ke versi aman terbaru untuk menutup celah kerentanan sistem.

---

### 04. Audit Layanan & Penonaktifan Service Tidak Terpakai
**Konfigurasi / Perintah (Ubuntu Server `192.168.14.5`):**
```bash
sudo systemctl disable --now avahi-daemon cups 2>/dev/null || true
sudo ss -tulpn
```
**Output Screenshot:**
![04 Service Audit](evidence/04_service_audit_ss.png)

**Penjelasan:** Layanan yang tidak dibutuhkan (`avahi-daemon`, `cups`) telah dinonaktifkan sehingga hanya layanan esensial (`nginx`, `sshd`, dan backend lokal) yang aktif.

---

### 05. Penghapusan Akun Default (*User Audit*)
**Konfigurasi / Perintah (Ubuntu Server `192.168.14.5`):**
```bash
sudo deluser --remove-home vboxuser
awk -F: '$3 >= 1000 {print $1, $3, $6}' /etc/passwd
```
**Output Screenshot:**
![05 User Audit](evidence/05_user_audit_passwd.png)

**Penjelasan:** Akun default `vboxuser` telah dihapus permanen beserta direktori *home*-nya dan digantikan oleh akun administrator khusus `admin_pirotech`.

---

## Tahap 2: Pengamanan Akses SSH & Proteksi Fail2ban (Kategori A)

### 06. Konfigurasi SSH Sebelum Hardening (*SSH Before*)
**Konfigurasi / Perintah (Ubuntu Server `192.168.14.5`):**
```bash
grep -E "^#?(Port|PermitRootLogin|PasswordAuthentication|PubkeyAuthentication)" /etc/ssh/sshd_config
```
**Output Screenshot:**
![06 SSH Config Before](evidence/06_ssh_config_before.png)

**Penjelasan:** Konfigurasi `/etc/ssh/sshd_config` masih menggunakan pengaturan bawaan (`#Port 22`, `#PermitRootLogin`, dan login berbasis password masih aktif).

---

### 07. Konfigurasi SSH Setelah Hardening (*SSH After*)
**Konfigurasi / Perintah:**
```bash
# CyberOps VM: Buat & kirim SSH Key
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
ssh-copy-id -i ~/.ssh/id_rsa.pub admin_pirotech@192.168.14.5
```
```text
# Ubuntu Server: /etc/ssh/sshd_config
Port 2222
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
PermitEmptyPasswords no
LogLevel VERBOSE
```
```bash
# Ubuntu Server: Terapkan konfigurasi & nonaktifkan ssh.socket
sudo sshd -t
sudo systemctl disable --now ssh.socket
sudo systemctl enable --now ssh.service
sudo systemctl restart ssh
grep -E "^(Port|PermitRootLogin|PubkeyAuthentication|PasswordAuthentication|PermitEmptyPasswords)" /etc/ssh/sshd_config
```
**Output Screenshot:**
![07 SSH Config After](evidence/07_ssh_config_after.png)

**Penjelasan:** Port SSH dipindah ke `2222`, login `root` langsung dimatikan, autentikasi password dinonaktifkan, dan akses diwajibkan menggunakan *SSH Public Key*.

---

### 08. Pengujian Penolakan Login Ilegal SSH (*Failed Login Test*)
**Konfigurasi / Perintah (CyberOps VM `192.168.14.100`):**
```bash
ssh -p 22 admin_pirotech@192.168.14.5
ssh -p 2222 root@192.168.14.5
ssh -p 2222 -o PubkeyAuthentication=no admin_pirotech@192.168.14.5
```
**Output Screenshot:**
![08 SSH Login Failed After](evidence/08_ssh_login_failed_after.png)

**Penjelasan:** Ketiga percobaan ditolak sesuai aturan: port `22` (`Connection refused`), login `root` pada port `2222` (`Permission denied (publickey)`), dan login tanpa SSH Key (`Permission denied (publickey)`).

---

### 09. Pemblokiran Otomatis Brute-Force dengan Fail2ban
**Konfigurasi / Perintah:**
```ini
# /etc/fail2ban/filter.d/pirotech-ssh.conf
[Definition]
failregex = Connection closed by (?:authenticating|invalid) user .* <HOST> port \d+ \[preauth\]$
            Failed .* for .* from <HOST> port \d+.*$
            Disconnected from (?:authenticating|invalid) user .* <HOST> port \d+ \[preauth\]$
ignoreregex =
```
```ini
# /etc/fail2ban/jail.d/sshd-pirotech.conf
[sshd]
enabled = true
port = 2222
filter = pirotech-ssh
backend = systemd
journalmatch = _SYSTEMD_UNIT=ssh.service
maxretry = 3
findtime = 600
bantime = 3600
```
```bash
# CyberOps VM: Simulasi 4x gagal login
for i in {1..4}; do ssh -p 2222 -o PubkeyAuthentication=no -o ConnectTimeout=2 root@192.168.14.5; done

# Ubuntu Server: Cek status pemblokiran
sudo fail2ban-client status sshd
```
**Output Screenshot:**
![09 Fail2ban SSHD Banned](evidence/09_fail2ban_sshd_banned.png)

**Penjelasan:** Custom filter Fail2ban berhasil membaca proses `sshd-session` Ubuntu 24.04 dan memblokir otomatis IP penyerang (`192.168.14.100`) setelah 3 kali gagal (`Currently banned: 1`; `bantime = 3600` pada baseline Fase 1, disesuaikan menjadi `600` detik saat demo Fase 2).

---

## Tahap 3: Firewall Whitelist UFW & Verifikasi Port Akhir (Kategori B - Akhir)

### 10. Konfigurasi Firewall UFW (*Whitelist Policy*)
**Konfigurasi / Perintah (Ubuntu Server `192.168.14.5`):**
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 80/tcp comment 'Nginx HTTP Gateway'
sudo ufw allow 2222/tcp comment 'Custom SSH Port'
sudo ufw enable
sudo ufw status verbose
```
**Output Screenshot:**
![10 UFW Firewall Status](evidence/10_ufw_firewall_status.png)

**Penjelasan:** UFW aktif dengan kebijakan default menolak seluruh trafik masuk (`deny incoming`) dan hanya mengizinkan port `80/tcp` serta `2222/tcp`.

---

### 11. Pemindaian Port Akhir (*Nmap After*)
**Konfigurasi / Perintah (CyberOps VM `192.168.14.100`):**
```bash
nmap -Pn -sV -p 22,80,2222,3000 192.168.14.5
```
**Output Screenshot:**
![11 Nmap Scan After](evidence/11_nmap_scan_after.png)

**Penjelasan:** Setelah UFW aktif dan Adapter NAT dimatikan, port `22/tcp` dan `3000/tcp` berstatus `filtered` (tertutup), sedangkan hanya `80/tcp` dan `2222/tcp` yang berstatus `open`.

---

## Tahap 4: Hardening API Gateway, Least Privilege & Logging (Kategori C)

### 12. Penyembunyian Server Banner (*Server Tokens Off*)
**Konfigurasi / Perintah:**
```nginx
# /etc/nginx/nginx.conf (blok http)
server_tokens off;
```
```bash
# CyberOps VM: Verifikasi header
curl -I http://192.168.14.5/
```
**Output Screenshot:**
![12 Hardening Server Banner After](evidence/12_hardening_server_banner_after.png)

**Penjelasan:** Informasi versi Nginx tidak lagi ditampilkan pada header HTTP (`Server: nginx`), mengurangi risiko *fingerprinting* oleh penyerang.

---

### 13. Penerapan HTTP Security Headers
**Konfigurasi / Perintah:**
```nginx
# /etc/nginx/sites-available/pirotech
add_header X-Frame-Options "DENY" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;
```
```bash
# CyberOps VM: Verifikasi header
curl -I http://192.168.14.5/
```
**Output Screenshot:**
![13 Hardening Security Headers After](evidence/13_hardening_security_headers_after.png)

**Penjelasan:** Seluruh *security headers* aktif pada respons HTTP untuk melindungi klien dari *clickjacking*, *XSS*, dan *MIME-sniffing*.

---

### 14. Pemblokiran Debug Endpoint (`/api/debug/` -> `403 Forbidden`)
**Konfigurasi / Perintah:**
```nginx
# /etc/nginx/sites-available/pirotech
location ^~ /api/debug/ {
    return 403 '{"error": "Forbidden - Debug endpoints disabled in production"}\n';
    add_header Content-Type application/json;
}
```
```bash
# CyberOps VM: Uji akses ulang
curl -i http://192.168.14.5/api/debug/env
```
**Output Screenshot:**
![14 Hardening Env Leak After](evidence/14_hardening_env_leak_after.png)

**Penjelasan:** Akses ke endpoint debug kini langsung diblokir oleh Nginx dengan respons `HTTP/1.1 403 Forbidden`.

---

### 15. Penerapan Rate Limiting pada Auth Endpoint (`429 Too Many Requests`)
**Konfigurasi / Perintah:**
```nginx
# /etc/nginx/sites-available/pirotech
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;

location /api/auth/ {
    limit_req zone=api_limit burst=5 nodelay;
    limit_req_status 429;
    proxy_pass http://127.0.0.1:3000;
}
```
```bash
# CyberOps VM: Uji spam request
for i in {1..15}; do curl -s -o /dev/null -w "%{http_code}\n" http://192.168.14.5/api/auth/login; done
```
**Output Screenshot:**
![15 Hardening Rate Limit After](evidence/15_hardening_ratelimit_after.png)

**Penjelasan:** Permintaan berlebih yang melampaui batas `5 req/s` (`burst=5`) otomatis ditolak dengan status `HTTP 429 Too Many Requests`.

---

### 16. Proteksi Aktuator Buzzer dari Manipulasi Sepihak (`401 Unauthorized`)
**Konfigurasi / Perintah:**
```nginx
# /etc/nginx/sites-available/pirotech
# Profil Fase 2 (~/pirotech_nginx_safe.conf): tolak metode mutasi PUT tanpa token sah X-Actuator-Token
# (Pada baseline Fase 1 configs/nginx_pirotech.conf seluruh metode non-GET ditolak langsung dengan 401)
location /control/buzzer.json {
    set $unauth 0;
    if ($request_method = PUT) {
        set $unauth 1;
    }
    if ($http_x_actuator_token = "PIROTECH-SEC-TOKEN-2026") {
        set $unauth 0;
    }
    if ($unauth = 1) {
        return 401 '{"error": "Unauthorized: actuator token required"}\n';
    }
    proxy_pass http://127.0.0.1:3000;
}
```
```bash
# Ubuntu Server: Aktifkan penegakan token ganda pada backend Node.js (server.js)
# ENFORCE_ACTUATOR_TOKEN=true node /var/www/pirotech/server.js

# CyberOps VM: Uji manipulasi PUT tanpa header X-Actuator-Token
curl -i -X PUT -H "Content-Type: application/json" -d '{"status":"ON"}' http://192.168.14.5/control/buzzer.json
```
**Output Screenshot:**
![16 Hardening Buzzer Tamper After](evidence/16_hardening_buzzer_tamper_after.png)

**Penjelasan:** Permintaan mutasi `PUT` ke endpoint aktuator `/control/buzzer.json` tanpa header autentikasi sah `X-Actuator-Token` langsung ditolak di Nginx (`pirotech_nginx_safe.conf`) dengan status **`HTTP 401 Unauthorized`**, serta diperkuat di lapisan backend Node.js (`server.js`) melalui variabel **`ENFORCE_ACTUATOR_TOKEN=true`**.

---

### 17. Eksternalisasi Kredensial (`.env`) & Least Privilege File Permissions
**Konfigurasi / Perintah (Ubuntu Server `192.168.14.5`):**
```bash
sudo tee /var/www/pirotech/.env > /dev/null << 'EOF'
NODE_ENV=production
PORT=3000
FIREBASE_PROJECT_ID=pirotech-iot-prod
ACTUATOR_SECRET_TOKEN=PiRoTech_SecToken_98a7f6d5e4c3b2a1
EOF

sudo chown -R admin_pirotech:www-data /var/www/pirotech
sudo chmod -R 750 /var/www/pirotech
sudo chmod 600 /var/www/pirotech/.env
ls -la /var/www/pirotech
```
**Output Screenshot:**
![17 Least Privilege and Env](evidence/17_least_privilege_and_env.png)

**Penjelasan:** Token rahasia dipisahkan ke `/var/www/pirotech/.env` (tidak *hardcoded*), direktori dikunci `750` (`admin_pirotech:www-data`), dan file `.env` dikunci ketat `600` (`-rw-------`).

---

### 18. Pembatasan Ukuran Payload API Gateway (`HTTP 413`)
**Konfigurasi / Perintah:**
```nginx
# /etc/nginx/sites-available/pirotech (di dalam blok server)
client_max_body_size 100k; # Baseline Fase 1 (diperketat menjadi 10k pada profil aman Fase 2)
```
```bash
# CyberOps VM: Uji kirim payload 200KB
dd if=/dev/zero of=payload_200k.bin bs=1K count=200
curl -i -X POST --data-binary @payload_200k.bin http://192.168.14.5/sensor_data.json
```
**Output Screenshot:**
![18 Hardening Payload Limit 413](evidence/18_hardening_payload_limit_413.png)

**Penjelasan:** Pengiriman *payload* 200KB yang melebihi batas `100k` (maupun profil ketat `10k` pada Fase 2) langsung ditolak oleh Nginx dengan status `HTTP/1.1 413 Request Entity Too Large`.

---

### 19. Pencatatan Log Aktivitas Mencurigakan (*Suspicious Activity Logging*)
**Konfigurasi / Perintah:**
```nginx
# /etc/nginx/sites-available/pirotech (di dalam blok server)
access_log /var/log/nginx/pirotech_access.log combined;
error_log /var/log/nginx/pirotech_error.log warn;
```
```bash
# Ubuntu Server: Tampilkan log akses
sudo tail -n 15 /var/log/nginx/pirotech_access.log
```
**Output Screenshot:**
![19 Nginx Suspicious Activity Log](evidence/19_nginx_suspicious_activity_log.png)

**Penjelasan:** Seluruh aktivitas mencurigakan dari `192.168.14.100` (termasuk `POST` yang ditolak dengan kode `413`) terekam lengkap di `/var/log/nginx/pirotech_access.log`, serta diteruskan via Syslog (`nginx_pirotech`, UDP port `514`) ke Security Onion (`192.168.14.50`) pada integrasi Fase 2.