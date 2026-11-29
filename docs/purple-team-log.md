# Purple Team Loop Log — Infrastruktur Replika IoT PiRoTech (Minggu 9–13)

Dokumen ini mencatat rangkaian pengujian keamanan (*Red Team*), pemantauan dan korelasi SIEM/NIDS (*Blue Team*), penerapan kontrol mitigasi (*Hardening & Remediation*), serta verifikasi pasca-perbaikan pada infrastruktur replika sistem IoT **PiRoTech — Smart Plastic Pyrolysis Monitoring**. Seluruh aktivitas dijalankan pada lingkungan laboratorium terisolasi (*VirtualBox Host-Only Network*) tanpa menyentuh perangkat keras maupun sistem produksi milik mitra.

---

## 1. Ringkasan Topologi, Spesifikasi Node & Alokasi IP Lab

Seluruh pengujian dan pemantauan lalu lintas jaringan berjalan pada segmen jaringan internal `192.168.14.0/24` dengan rincian konfigurasi node berikut:

| Peran Node | Hostname & User | Sistem Operasi / Versi Layanan | Alamat IP & Interface | Port & Fungsi dalam Pengujian |
| :--- | :--- | :--- | :--- | :--- |
| **Target Node (Replika IoT)** | `UbuntuServer` (`admin_pirotech`) | Ubuntu Server LTS, `nginx/1.28.3`, `OpenSSH 10.2p1`, Node.js | `192.168.14.5` | `80/tcp` (Nginx Reverse Proxy), `2222/tcp` (SSH kustom), `3000/tcp` (Backend PiRoTech lokal). |
| **SIEM & NIDS Sensor** | `SecOnion` (`analyst`) | Security Onion (*Import Mode* — Zeek/Bro, Suricata/Snort, Elasticsearch, Kibana) | `192.168.14.50` | `443/tcp` (Kibana & Squert Web UI), `22/tcp` (SSH *Auto-Ingestion* `.pcap`). |
| **Attacker & Analyst Node** | `secOps` (`analyst`) | Cisco CyberOps Workstation (`curl`, `nmap 7.80`, `ssh`, `tcpdump`, Wireshark, Firefox) | `192.168.14.100` (`enp0s3`) | Menjalankan skenario serangan, menangkap paket jaringan, dan memantau Kibana. |

---

## 2. Konfigurasi Hardening & Pertahanan yang Diterapkan

Sebelum dan selama siklus *Purple Team Loop* (Minggu 9–13), tim menerapkan kontrol pertahanan berlapis (*Defense-in-Depth*) pada **Ubuntu Server (`192.168.14.5`)**:

### A. Konfigurasi Reverse Proxy & API Gateway (`/etc/nginx/sites-available/pirotech`)

Nginx (`nginx/1.28.3`) bertindak sebagai gerbang utama di port `80/tcp` sebelum meneruskan permintaan ke backend internal Node.js (`127.0.0.1:3000`):

```nginx
# Pembatasan laju request (Rate Limiting) untuk mencegah HTTP Flood / DoS
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;

server {
    listen 80;
    server_name 192.168.14.5;

    # Pembatasan ukuran maksimum payload body untuk mencegah Payload Flooding
    client_max_body_size 10k;

    # 1. Penutupan endpoint sensitif / debug leak
    location /api/debug/ {
        return 403;
    }

    # 2. Perlindungan endpoint autentikasi dari brute-force & flood
    location /api/auth/ {
        limit_req zone=api_limit burst=5 nodelay;
        limit_req_status 429;
        proxy_pass http://127.0.0.1:3000;
    }

    # 3. Otorisasi kontrol aktuator buzzer (metode PUT wajib menyertakan token valid)
    location /control/buzzer.json {
        set $unauth 0;
        if ($request_method = PUT) {
            set $unauth 1;
        }
        if ($http_x_actuator_token = "PIROTECH-SEC-TOKEN-2026") {
            set $unauth 0;
        }
        if ($unauth = 1) {
            return 401;
        }
        proxy_pass http://127.0.0.1:3000;
    }

    # 4. Trafik dashboard monitoring & pembacaan telemetri sensor
    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

### B. Pengamanan Backend Aplikasi Node.js (`/var/www/pirotech/server.js`)

Backend Node.js dijalankan dengan variabel lingkungan `ENFORCE_ACTUATOR_TOKEN=true` dan hanya mendengarkan koneksi pada alamat loopback `127.0.0.1:3000` sehingga tidak dapat diakses langsung dari jaringan eksternal tanpa melewati pemeriksaan Nginx.

### C. Pengamanan Jaringan & Layanan SSH (`UFW` dan `Fail2ban`)

* **Firewall UFW:** Menutup seluruh port masuk secara default (`deny incoming`), memblokir akses eksternal ke port SSH bawaan (`22/tcp`) dan port internal Node.js (`3000/tcp`), serta hanya mengizinkan port `80/tcp` (HTTP) dan `2222/tcp` (SSH kustom).
* **Fail2ban (`/etc/fail2ban/jail.local`):** Memantau log autentikasi SSH pada port `2222/tcp` dengan kebijakan `maxretry = 3` dan `bantime = 600` (pemblokiran otomatis alamat IP penyerang selama 10 menit pada percobaan gagal ke-4).

---

## 3. Kronologi & Bukti Eksekusi Purple Team Loop

Seluruh berkas tangkapan layar bukti pengujian tersimpan pada direktori `docs/purple-team-evidence/`.

---

### Skenario 1: Unauthorized Actuator Manipulation (`PUT /control/buzzer.json`)

#### Tahap 1 & 2 — Kondisi Awal (Rentan) & Eksploitasi Red Team

Pada kondisi awal sebelum validasi token diaktifkan (`ENFORCE_ACTUATOR_TOKEN=false` dan `$unauth 0` pada Nginx), endpoint kontrol aktuator `/control/buzzer.json` menerima perintah HTTP `PUT` tanpa header autentikasi sehingga penyerang dapat mematikan alarm keselamatan reaktor dari jarak jauh.

```bash
curl -i -X PUT -H "Content-Type: application/json" -d 'false' http://192.168.14.5/control/buzzer.json
```

##### Gambar 1.1 — Eksploitasi Manipulasi Aktuator Buzzer Berhasil (`HTTP 200 OK` & Status `SILENT`)

![Gambar 1.1 — Eksploitasi Manipulasi Aktuator Buzzer Berhasil](purple-team-evidence/pt_01_s1_attack_success.png)

| Panel / Komponen Sistem | Observasi Teknis & Hasil Eksekusi |
| :--- | :--- |
| **Wireshark (`enp0s3`)** | Filter `tcp.dstport == 80 && http.request && !(http.request.method == "GET")` menangkap `Frame 97060` dari `192.168.14.100` menuju `192.168.14.5` berupa paket `PUT /control/buzzer.json` (`Length: 217`). |
| **Terminal CyberOps (`analyst@secOps`)** | Perintah `curl -i -X PUT` berhasil dieksekusi dengan balasan **`HTTP/1.1 200 OK`** (`Server: nginx/1.28.3`) dan body `false`. |
| **Dashboard PiRoTech (`192.168.14.5`)** | Indikator kontrol **Silent Buzzer** pada antarmuka web berubah dari hijau menjadi merah **`SILENT`** disertai peringatan *"Buzzer dimatikan (Silent Mode)"*. |
| **Terminal Ubuntu Server (`admin_pirotech`)** | Menampilkan parameter aktif sebelum remediasi (`ENFORCE_ACTUATOR_TOKEN=false`) dan pembacaan endpoint lokal yang mengembalikan nilai `false`. |

---

#### Tahap 3 — Deteksi Serangan di Security Onion (`Kibana`)

Paket transaksi jaringan diindeks ke dalam indeks `seconion:logstash-import-2026.11.29` pada Elasticsearch Security Onion dan dikorelasikan melalui **Discover - Kibana**.

##### Gambar 1.2 — Korelasi Log Serangan `PUT /control/buzzer.json` (`Status 200`) pada Kibana

![Gambar 1.2 — Korelasi Log Serangan PUT pada Kibana](purple-team-evidence/pt_02_s1_so_detection.png)

| Sumber Log di Kibana (`13:10:56`) | Rincian Field & Indikator Forensik |
| :--- | :--- |
| **Syslog Nginx (`nginx_pirotech`)** | Mencatat permintaan `"PUT /control/buzzer.json HTTP/1.1" 200 15` dari IP sumber `192.168.14.100` dengan user-agent `curl/7.81.0`. |
| **Zeek / Bro HTTP Log** | Mengonfirmasi transaksi jaringan dari `"id.orig_h":"192.168.14.100"` (`id.orig_p: 53230`) menuju `"id.resp_h":"192.168.14.5"` (`id.resp_p: 80`) dengan `"method":"PUT"`, `"uri":"/control/buzzer.json"`, `"request_body_len":5`, `"status_code":200`, dan `"status_msg":"OK"`. |

---

#### Tahap 4 & 5 — Containment, Remediation & Verifikasi Blokir

Tim Blue Team mengaktifkan aturan validasi header `X-Actuator-Token` pada Nginx dan menjalankan ulang backend Node.js dengan `ENFORCE_ACTUATOR_TOKEN=true` (`./mode_kebal.sh`). Selanjutnya, Red Team mengulangi perintah eksploitasi yang sama tanpa menyertakan token autentikasi.

##### Gambar 1.3 — Verifikasi Penolakan Eksploitasi Ulang (`HTTP 401 Unauthorized` & Buzzer `AKTIF`)

![Gambar 1.3 — Verifikasi Penolakan Eksploitasi Ulang](purple-team-evidence/pt_03_s1_verified_blocked.png)

| Panel / Komponen Sistem | Observasi Teknis & Hasil Eksekusi |
| :--- | :--- |
| **Wireshark (`enp0s3`)** | Paket `Frame 5736` (`PUT /control/buzzer.json`) kembali dikirim dari `192.168.14.100` ke `192.168.14.5` dengan rincian header HTTP terlihat pada panel *Packet Bytes*. |
| **Terminal CyberOps (`analyst@secOps`)** | Eksekusi ulang `~/auto_test.sh curl -i -X PUT ...` langsung ditolak oleh server dengan **`HTTP/1.1 401 Unauthorized`** dan pesan JSON `{"error": "Unauthorized: actuator token required"}`. |
| **Dashboard PiRoTech (`192.168.14.5`)** | Grafik pemantauan suhu reaktor tetap berjalan normal dan tombol **Silent Buzzer** bertahan hijau **`AKTIF`**. |

##### Gambar 1.4 — Deteksi Upaya Manipulasi Terblokir (`Status 401`) pada Kibana

![Gambar 1.4 — Deteksi Upaya Manipulasi Terblokir pada Kibana](purple-team-evidence/pt_04_s1_so_blocked_detection.png)

| Sumber Log di Kibana (`13:16:14`) | Rincian Field & Indikator Forensik |
| :--- | :--- |
| **Syslog Nginx (`nginx_pirotech`)** | Mencatat penolakan permintaan `"PUT /control/buzzer.json HTTP/1.1" 401 51` dari `192.168.14.100`. |
| **Zeek / Bro HTTP Log** | Mengonfirmasi atribut `"id.orig_h":"192.168.14.100"`, `"id.resp_h":"192.168.14.5"`, `"method":"PUT"`, `"uri":"/control/buzzer.json"`, `"status_code":401`, dan `"status_msg":"Unauthorized"`. |

---

### Skenario 2: Application DoS (HTTP Flood) & Payload Flooding

#### Tahap 1, 2 & 5 — Simulasi Banjir Request & Payload Besar terhadap Kontrol Pertahanan

Skenario ini menguji efektivitas pembatasan lalu lintas pada gerbang Nginx (`nginx/1.28.3`) terhadap dua vektor serangan ketersediaan (*Availability*):

1. **HTTP Flood (Rate Limiting):** Mengirimkan 15 permintaan HTTP beruntun ke `/api/auth/lookup?username=admin` terhadap aturan `rate=5r/s` dan `burst=5 nodelay`.
2. **Payload Flooding (`200 KB`):** Mengirimkan berkas biner `flood_200k.bin` berukuran `200 KB` melalui metode `POST` ke `/sensor_data.json` terhadap aturan `client_max_body_size 10k`.

##### Gambar 2.1 — Pemblokiran Serangan HTTP Flood (`HTTP 429`) dan Payload Flooding (`HTTP 413`)

![Gambar 2.1 — Pemblokiran Serangan HTTP Flood dan Payload Flooding](purple-team-evidence/pt_05_s2_dos_flood_blocked.png)

| Panel / Komponen Sistem | Observasi Teknis & Hasil Eksekusi |
| :--- | :--- |
| **Wireshark (`enp0s3`)** | Filter `ip.src == 192.168.14.5 && http.response.code >= 400` menampilkan deretan respons penolakan dari server (`Frame 886`–`963`) berstatus **`HTTP/1.1 429 Too Many Requests`** (`Length: 550`), diikuti `Frame 974` berstatus **`HTTP/1.1 413 Request Entity Too Large`** (`Length: 566`). |
| **Terminal CyberOps (`analyst@secOps`)** | Memperlihatkan mekanisme *rate limiting* bekerja: `Request #1` hingga `Request #7` lolos (`HTTP 200`) sesuai kuota *burst*, sedangkan `Request #8`, `Request #9`, dan `Request #10` langsung tertahan dengan **`HTTP 429`**. |
| **Dashboard PiRoTech (`192.168.14.5`)** | Halaman monitoring tetap responsif menampilkan `Suhu Saat Ini: 135.0 °C (Overheat!)`, `Status: OVERHEAT`, `Durasi Proses: 21:19:11`, dan grafik suhu tanpa gangguan layanan. |

---

#### Tahap 3 — Deteksi Anomali DoS & Payload Besar di Security Onion (`Kibana`)

Analis menyaring seluruh penolakan serangan DoS menggunakan query `"429" OR "413"` pada **Discover - Kibana**.

##### Gambar 2.2 — Deteksi Lonjakan Anomali `HTTP 429` dan `HTTP 413` pada Kibana

![Gambar 2.2 — Deteksi Lonjakan Anomali 429 dan 413 pada Kibana](purple-team-evidence/pt_06_s2_so_dos_detection.png)

| Komponen Tampilan Kibana | Rincian Field & Indikator Forensik |
| :--- | :--- |
| **Histogram & Ringkasan Hits** | Query `"429" OR "413"` menghasilkan **`18 hits`** dengan lonjakan tajam pada grafik batang sebanyak `Count: 16` peristiwa dalam satu detik (`14:25:47`). |
| **Syslog Nginx (`14:26:47.363`)** | Mencatat penolakan unggahan payload besar `"POST /sensor_data.json HTTP/1.1" 413 192`. |
| **Zeek / Bro HTTP Log (`14:26:47.291`)** | Mengonfirmasi atribut `"id.orig_h":"192.168.14.100"`, `"id.resp_h":"192.168.14.5"`, `"method":"POST"`, `"uri":"/sensor_data.json"`, `"response_body_len":192`, `"status_code":413`, dan `"status_msg":"Request Entity Too Large"`. |

---

### Skenario 3: API Reconnaissance, Debug Leak & SSH Brute-Force

#### Tahap 1, 2 & 5 — Pengujian Pemindaian Port, Kebocoran Debug & Brute-Force SSH

Skenario ini menguji pertahanan perimeter dan layanan autentikasi melalui tiga vektor berantai:

1. **Port Scanning (`nmap -Pn -sV -p 22,80,2222,3000 192.168.14.5`):** Memeriksa status keterbukaan port jaringan.
2. **Debug Endpoint Leak (`curl -i -s http://192.168.14.5/api/debug/env`):** Menguji penutupan jalur debug sensitif.
3. **SSH Brute-Force (`ssh -p 2222` 4x percobaan):** Menguji ketahanan layanan `OpenSSH 10.2p1` dan pemblokiran otomatis oleh Fail2ban.

##### Gambar 3.1 — Hasil Pemindaian `Nmap`, Penolakan `HTTP 403`, dan Blokir SSH Port `2222`

![Gambar 3.1 — Hasil Pemindaian Nmap, Penolakan HTTP 403, dan Blokir SSH](purple-team-evidence/pt_07_s3_recon_bruteforce_blocked.png)

| Panel / Komponen Sistem | Observasi Teknis & Hasil Eksekusi |
| :--- | :--- |
| **Wireshark (`enp0s3`)** | Filter `ip.addr == 192.168.14.5 && (tcp.port == 2222 \|\| tcp.port == 22 \|\| tcp.port == 3000 \|\| http.response.code == 403)` merekam pertukaran TCP berulang pada port `2222` (`52254` $\leftrightarrow$ `2222`), sedangkan panel *Packet Details* (`Frame 438`) menunjukkan paket *probe* `TCP SYN` menuju `Dst Port: 22` yang dijatuhkan oleh firewall. |
| **Terminal CyberOps — Hasil Nmap 7.80** | Port `22/tcp` (`ssh`) dan `3000/tcp` (`ppp`/Node.js internal) berstatus **`filtered`** oleh firewall UFW; hanya `80/tcp` (`nginx 1.28.3`) dan `2222/tcp` (`OpenSSH 10.2p1`) yang berstatus `open`. |
| **Terminal CyberOps — Endpoint Debug** | Permintaan ke `/api/debug/env` langsung ditolak oleh Nginx dengan **`HTTP/1.1 403 Forbidden`** (`Content-Length: 64`). |
| **Terminal CyberOps — SSH Brute-Force** | Percobaan koneksi SSH ke port `2222` ditolak (`Permission denied (publickey)`) sebelum akhirnya IP sumber diblokir oleh *jail* `sshd` Fail2ban pada percobaan ke-4. |

---

#### Tahap 3 — Deteksi Akses Debug Terlarang (`403`) & Alert NIDS Snort di Kibana

Upaya pengintaian endpoint `/api/debug/env` terdeteksi secara berlapis oleh log aplikasi Nginx, analisis protokol Zeek, serta tanda tangan intrusi jaringan (*NIDS rule*) pada Snort Security Onion.

##### Gambar 3.2 — Korelasi Log `HTTP 403` dan Alert Snort `GPL WEB_SERVER 403 Forbidden` pada Kibana

![Gambar 3.2 — Korelasi Log HTTP 403 dan Alert Snort pada Kibana](purple-team-evidence/pt_08_s3_so_403_detection.png)

| Sumber Log di Kibana (`15:01:55`) | Rincian Field & Indikator Forensik |
| :--- | :--- |
| **Syslog Nginx (`15:01:55.789`)** | Mencatat permintaan `"GET /api/debug/env HTTP/1.1" 403 64 "-" "curl/7.81.0"` dari `192.168.14.100`. |
| **Zeek / Bro HTTP Log (`15:01:55.780`)** | Mengonfirmasi atribut `"id.orig_h":"192.168.14.100"`, `"id.orig_p":43772`, `"id.resp_h":"192.168.14.5"`, `"id.resp_p":80`, `"method":"GET"`, `"uri":"/api/debug/env"`, `"response_body_len":64`, `"status_code":403`, dan `"status_msg":"Forbidden"`. |
| **Alert NIDS Snort (`sguild.log` — `15:01:55.000`)** | Sensor Snort mendeteksi pola pengintaian web dan membangkitkan alert **`GPL WEB_SERVER 403 Forbidden`** (`gid: 1`, `sid: 2101201`, `Classification: attempted-recon`, `Priority: 2`) untuk lalu lintas `192.168.14.5:80 -> 192.168.14.100:43772`. |

---

## 4. Catatan Teknis & Penanganan Kendala (*Troubleshooting Log*)

Selama proses integrasi antara CyberOps VM (`192.168.14.100`), Ubuntu Server (`192.168.14.5`), dan Security Onion (`192.168.14.50`), ditemukan tujuh kendala teknis infrastruktur virtual yang berhasil dianalisis dan diselesaikan sebagai berikut:

| No | Kendala / Eror yang Ditemukan | Analisis Akar Masalah (*Root Cause*) | Solusi Teknis yang Diterapkan |
| :--- | :--- | :--- | :--- |
| **1** | **Tampilan Kibana didominasi ribuan log `GET` sehingga paket serangan `PUT` sulit ditemukan.** | Halaman web Dashboard PiRoTech yang terbuka di Firefox melakukan *polling* otomatis setiap 2 detik ke `/sensor_data.json` dan `/control/buzzer.json`. | Menggunakan query pencarian spesifik di Kibana (seperti `"buzzer.json" AND "PUT"` atau `"429" OR "413"`) serta memasang filter pengecualian polling `.json` pada Wireshark. |
| **2** | **Paket keluar dari CyberOps VM yang direkam ke `.pcap` menghasilkan `0 hits` saat diimpor ke Kibana.** | Fitur *TCP Checksum Offloading* pada kartu jaringan virtual `enp0s3` membuat paket keluar memiliki nilai checksum kosong sehingga diabaikan oleh mesin analisis Zeek/Bro di Security Onion. | Menonaktifkan *checksum offloading* sebelum perekaman paket dengan perintah `sudo ethtool -K enp0s3 tx off rx off`. |
| **3** | **Log serangan gagal (`401`, `429`, `413`, `403`, `2222`) tidak muncul otomatis di Kibana.** | VM Security Onion bawaan Cisco beroperasi dalam **Import Mode** (`seconion-import`) yang hanya memproses file `.pcap` melalui `so-import-pcap`, bukan memantau jaringan secara *live*. | Membangun *pipeline* otomatis (`~/auto_test.sh` di CyberOps VM dan loop pemantau `/tmp/auto_ingest` di `~/auto_onion.sh` Security Onion) agar setiap pengujian langsung terekam, terkirim, dan terimpor ke Kibana. |
| **4** | **File `.pcap` hasil tangkapan `tcpdump` berukuran kosong (`0 bytes`).** | Menjalankan perintah `sudo tcpdump ... &` di latar belakang saat waktu *cache* password `sudo` habis menyebabkan proses tertahan menunggu input password tanpa merekam paket. | Menambahkan perintah `sudo -v` di awal skrip sebelum menjalankan proses latar belakang dan melakukan verifikasi ukuran file `.pcap` sebelum pengiriman. |
| **5** | **Tidak dapat melakukan *copy-paste* perintah panjang ke jendela konsol VirtualBox Security Onion.** | Layanan *VirtualBox Guest Additions* belum aktif pada VM Security Onion dan terminal Linux tidak menggunakan kombinasi tombol `Ctrl + V`. | Membuka akses SSH dari jaringan lab melalui `sudo so-allow` (peran Analyst `192.168.14.0/24`) sehingga konfigurasi dapat ditempel dengan mudah melalui SSH Windows PowerShell. |
| **6** | **Koneksi SSH dari CyberOps VM ke Ubuntu Server terputus/timeout setelah Skenario 3.** | Pengujian percobaan gagal login SSH pada port `2222` memicu aturan *jail* `sshd` pada Fail2ban sehingga memblokir alamat IP `192.168.14.100` selama 10 menit. | Membuka blokir IP secara manual menggunakan `sudo fail2ban-client set sshd unbanip 192.168.14.100` dan mengintegrasikannya ke dalam skrip reset `~/mode_serang.sh`. |
| **7** | **Skrip otomatisasi dan cadangan konfigurasi di `/tmp` hilang setelah VM dimatikan.** | Direktori `/tmp` pada sistem operasi Linux bersifat sementara (*volatile*) dan dibersihkan secara otomatis setiap kali sistem melakukan *reboot* atau *poweroff*. | Memindahkan seluruh skrip demo (`~/mode_serang.sh`, `~/mode_kebal.sh`, `~/auto_onion.sh`, `~/auto_test.sh`, `~/demo_s1.sh`–`~/demo_s3.sh`) dan cadangan konfigurasi Nginx ke direktori permanen `/home/<user>` (`~`). |
