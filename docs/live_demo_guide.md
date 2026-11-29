# Dokumentasi Skrip Otomatisasi & Panduan Live Demo (Presentasi Final)

Dokumen ini berisi rincian teknis seluruh skrip otomatisasi yang telah disimpan secara permanen di direktori `home` (`~`) pada ketiga Virtual Machine, fungsi dan cara kerja tiap baris skrip, serta prosedur eksekusi cepat (*1 baris per tahap*) saat sesi **Live Demo** berlangsung di kelas.

---

## 1. Inventaris & Cara Kerja Skrip di Setiap VM

### A. Ubuntu Server (`192.168.14.5` — User: `admin_pirotech`)

#### 1. Cadangan Konfigurasi Nginx (`~/pirotech_nginx_vuln.conf` & `~/pirotech_nginx_safe.conf`)

* **Fungsi:** Menyimpan dua profil konfigurasi Nginx (`nginx/1.28.3`) secara permanen agar perpindahan antara kondisi rentan (sebelum mitigasi Skenario 1) dan kondisi aman (setelah mitigasi) dapat dilakukan dalam hitungan detik tanpa menyunting berkas konfigurasi secara manual saat presentasi.
* **Perbedaan Utama:**
  * `~/pirotech_nginx_vuln.conf`: Mengatur `set $unauth 0;` pada blok `location /control/buzzer.json` sehingga permintaan `PUT` tanpa token tetap diteruskan ke backend Node.js.
  * `~/pirotech_nginx_safe.conf`: Mengatur `set $unauth 1;` pada blok `location /control/buzzer.json` sehingga setiap permintaan `PUT` tanpa header `X-Actuator-Token` yang sah langsung ditolak dengan `HTTP/1.1 401 Unauthorized`.

#### 2. Skrip Reset ke Kondisi Awal (`~/mode_serang.sh`)

* **Fungsi:** Mengembalikan seluruh layanan di Ubuntu Server ke kondisi awal sebelum Skenario 1 dijalankan, sekaligus membersihkan sisa pemblokiran IP dari pengujian sebelumnya.
* **Cara Kerja:**
  1. Menghapus IP CyberOps (`192.168.14.100`) dari daftar blokir Fail2ban (`unbanip`) agar akses demo berjalan lancar.
  2. Menyalin profil rentan `~/pirotech_nginx_vuln.conf` ke `/etc/nginx/sites-available/pirotech` dan memuat ulang layanan Nginx (`systemctl reload nginx`).
  3. Menghentikan proses Node.js lama (`pkill -f "node"`), lalu menjalankan ulang `/var/www/pirotech/server.js` di latar belakang dengan mode `ENFORCE_ACTUATOR_TOKEN=false`.
  4. Mengecek endpoint lokal `http://127.0.0.1:3000/control/buzzer.json` untuk memastikan status awal **Silent Buzzer** bernilai `true` (hijau **`AKTIF`**).
* **Kode Sumber (`~/mode_serang.sh`):**

  ```bash
  #!/bin/bash
  sudo fail2ban-client set sshd unbanip 192.168.14.100 2>/dev/null || true
  sudo cp ~/pirotech_nginx_vuln.conf /etc/nginx/sites-available/pirotech
  sudo systemctl reload nginx
  pkill -f "node" 2>/dev/null || true
  (cd /var/www/pirotech && ENFORCE_ACTUATOR_TOKEN=false nohup node server.js > /tmp/pirotech_node.log 2>&1 &)
  sleep 1
  echo -n "Status Buzzer Awal: "
  curl -s http://127.0.0.1:3000/control/buzzer.json
  echo -e "\n[SIAP DEMO] Ubuntu Server kembali ke kondisi awal (rentan Skenario 1)."
  ```

#### 3. Skrip Aktivasi Pertahanan (`~/mode_kebal.sh`)

* **Fungsi:** Menerapkan kontrol mitigasi (*Containment & Remediation*) pada Tahap 4 Skenario 1 untuk menutup celah manipulasi aktuator buzzer.
* **Cara Kerja:**
  1. Menyalin profil aman `~/pirotech_nginx_safe.conf` ke `/etc/nginx/sites-available/pirotech` dan memuat ulang Nginx tanpa memutus layanan.
  2. Memulai ulang layanan backend Node.js dengan mengaktifkan validasi token ketat (`ENFORCE_ACTUATOR_TOKEN=true`), yang sekaligus memulihkan status buzzer kembali aman (`true` / hijau **`AKTIF`**).
  3. Memverifikasi kesiapan layanan melalui `curl` lokal.
* **Kode Sumber (`~/mode_kebal.sh`):**

  ```bash
  #!/bin/bash
  sudo cp ~/pirotech_nginx_safe.conf /etc/nginx/sites-available/pirotech
  sudo systemctl reload nginx
  pkill -f "node" 2>/dev/null || true
  (cd /var/www/pirotech && ENFORCE_ACTUATOR_TOKEN=true nohup node server.js > /tmp/pirotech_node.log 2>&1 &)
  sleep 1
  echo -n "Status Buzzer Setelah Mitigasi: "
  curl -s http://127.0.0.1:3000/control/buzzer.json
  echo -e "\n[AMAN] Pertahanan Nginx & Token Node.js aktif!"
  ```

---

### B. Security Onion (`192.168.14.50` — User: `analyst`)

#### Skrip Pemantau Paket Otomatis (`~/auto_onion.sh`)

* **Fungsi:** Mengubah alur kerja Security Onion *Import Mode* menjadi otomatis sehingga analis tidak perlu mengetik perintah `sudo so-import-pcap` secara manual setiap kali simulasi serangan selesai dijalankan.
* **Cara Kerja:**
  1. Memastikan direktori antrean `/tmp/auto_ingest` tersedia.
  2. Menjalankan perulangan tanpa henti (`while true`) setiap 2 detik untuk memeriksa keberadaan berkas berekstensi `.pcap` di dalam `/tmp/auto_ingest/`.
  3. Setiap berkas `.pcap` yang masuk langsung diproses menggunakan `so-import-pcap` (memicu analisis Zeek/Bro, alert Snort NIDS, dan pengindeksan log ke Elasticsearch/Kibana), lalu berkas tersebut dihapus (`rm -f`) agar tidak diproses dua kali.
* **Kode Sumber (`~/auto_onion.sh`):**

  ```bash
  #!/bin/bash
  mkdir -p /tmp/auto_ingest
  echo "[AKTIF] Pemantau otomatis Security Onion berjalan..."
  sudo bash -c 'while true; do for f in /tmp/auto_ingest/*.pcap; do [ -f "$f" ] && so-import-pcap "$f" && rm -f "$f"; done; sleep 2; done'
  ```

---

### C. CyberOps Workstation (`192.168.14.100` — User: `analyst`, Interface: `enp0s3`)

#### 1. Skrip Pembungkus Perekaman & Pengiriman (`~/auto_test.sh`)

* **Fungsi:** Membungkus perintah serangan apa pun agar lalu lintas jaringannya otomatis direkam ke `.pcap`, diperbaiki checksum-nya, dan dikirim ke folder antrean Security Onion.
* **Cara Kerja:**
  1. Mendeteksi nama *interface* jaringan virtual pada segmen `192.168.14.x` (`enp0s3`) secara otomatis.
  2. Memvalidasi sesi `sudo -v` di awal dan menonaktifkan *TCP checksum offloading* (`ethtool -K "$IFACE" tx off rx off`) agar paket keluar terbaca valid oleh Zeek.
  3. Menjalankan `tcpdump` di latar belakang untuk merekam khusus paket menuju/dari `192.168.14.5`, kemudian mengeksekusi perintah serangan yang diberikan (`"$@"`).
  4. Menghentikan `tcpdump`, menyalin berkas `.pcap` ke `/tmp/` Security Onion terlebih dahulu via `scp`, lalu memindahkannya secara atomik (`mv`) ke `/tmp/auto_ingest/` agar `so-import-pcap` hanya membaca berkas yang sudah selesai ditulis 100%.
* **Kode Sumber (`~/auto_test.sh`):**

  ```bash
  #!/bin/bash
  IFACE=$(ip -o -4 addr show | awk '/192\.168\.14\./ {print $2; exit}')
  FILE="/tmp/auto_$$.pcap"
  sudo -v
  sudo ethtool -K "$IFACE" tx off rx off 2>/dev/null || true
  sudo tcpdump -Z root -i "$IFACE" host 192.168.14.5 -w "$FILE" >/dev/null 2>&1 &
  sleep 1
  "$@"
  sleep 1
  sudo pkill tcpdump
  scp -q "$FILE" analyst@192.168.14.50:/tmp/
  ssh -q analyst@192.168.14.50 "mv /tmp/$(basename "$FILE") /tmp/auto_ingest/"
  rm -f "$FILE"
  echo -e "\n[AUTO-ONION] Log otomatis masuk ke Security Onion. Tunggu ~15 detik lalu Refresh Kibana."
  ```

#### 2. Tiga Pintasan Skenario Demo (`~/demo_s1.sh`, `~/demo_s2.sh`, `~/demo_s3.sh`)

* **`~/demo_s1.sh` (Skenario 1 — Manipulasi Aktuator Buzzer):** Mengirimkan perintah HTTP `PUT` dengan payload `'false'` ke `http://192.168.14.5/control/buzzer.json` tanpa header token. Dipakai dua kali: saat kondisi rentan (menghasilkan `HTTP/1.1 200 OK`) dan setelah mitigasi (menghasilkan `HTTP/1.1 401 Unauthorized`).
* **`~/demo_s2.sh` (Skenario 2 — Rate Limit & Payload Flood):** Menjalankan loop 15 kali permintaan HTTP ke `/api/auth/lookup?username=admin` untuk memicu pemblokiran rate limit (`HTTP 429`), dilanjutkan pembuatan berkas dummy `200 KB` via `dd` dan pengiriman `POST` ke `/sensor_data.json` untuk memicu penolakan ukuran payload (`HTTP/1.1 413 Request Entity Too Large`).
* **`~/demo_s3.sh` (Skenario 3 — Recon, Debug Leak & SSH Brute-Force):** Menjalankan pemindaian port `nmap -Pn -sV -p 22,80,2222,3000 192.168.14.5`, menguji akses endpoint terlarang `/api/debug/env` (`HTTP/1.1 403 Forbidden`), serta menjalankan 4 kali percobaan login SSH beruntun ke port `2222` hingga terblokir Fail2ban pada percobaan ke-4.

---

## 2. Persiapan dan Cara Penggunaan

Lakukan langkah persiapan singkat ini segera setelah kelompok Anda dipanggil atau beberapa menit sebelum giliran tampil:

1. **Nyalakan Ketiga VM** (Ubuntu Server `192.168.14.5`, Security Onion `192.168.14.50`, dan CyberOps VM `192.168.14.100`) — atau pilih **Restore Snapshot `LIVE_DEMO_SIAP`** di VirtualBox.
2. **Inisialisasi Ubuntu Server (`192.168.14.5`):**
   Buka terminal `admin_pirotech@UbuntuServer:~` dan jalankan:

   ```bash
   ./mode_serang.sh
   ```

   *(Pastikan muncul pesan `Status Buzzer Awal: true` dan `[SIAP DEMO]`).*
3. **Inisialisasi Security Onion (`192.168.14.50`):**
   Buka terminal `analyst@SecOnion:~` dan jalankan:

   ```bash
   ./auto_onion.sh
   ```

   *(Masukkan password `sudo` sekali dan biarkan jendela ini berjalan di latar belakang).*
4. **Tata Layar CyberOps VM (`192.168.14.100`) untuk Ditampilkan ke Proyektor:**
   * **Sisi Kiri Layar:** Buka **Firefox** dengan dua tab siap pakai:
     * **Tab 1:** Dashboard PiRoTech (`http://192.168.14.5/`) — pastikan kontrol **Silent Buzzer** tampil hijau **`AKTIF`**.
     * **Tab 2:** Discover Kibana (`https://192.168.14.50/app/kibana`) — pastikan rentang waktu di pojok kanan atas sudah diatur ke **`Today`** atau **`Last 7 days`**.
   * **Sisi Kanan Layar:** Buka **Terminal CyberOps (`analyst@secOps:~`)** dengan ukuran font yang jelas terbaca dari jarak jauh.

---

## 3. Alur Eksekusi Live Demo di Kelas (1 Baris per Tahap)

Ikuti urutan 5 tahap berikut secara berurutan saat mendemonstrasikan siklus *Purple Team Loop* di depan dosen penguji:

| Tahap | VM Tempat Eksekusi | Perintah 1 Baris | Hasil Visual & Poin Penjelasan Presentasi |
| :--- | :--- | :--- | :--- |
| **1. Skenario 1: Serangan Berhasil** | **CyberOps VM** (`~`) | `./demo_s1.sh` | **Terminal:** Muncul `HTTP/1.1 200 OK`.<br>**Firefox Tab 1:** Kontrol buzzer berubah merah **`SILENT`**.<br>**Firefox Tab 2 (Kibana):** Tunggu $\pm 15$ detik, ketik filter `"buzzer.json" AND "PUT"` lalu klik **Refresh** untuk menunjukkan log serangan `200` terdeteksi di Nginx & Zeek. |
| **2. Aktivasi Pertahanan** | **Ubuntu Server** (`~`) | `./mode_kebal.sh` | **Terminal:** Muncul `[AMAN] Pertahanan Nginx & Token Node.js aktif!`.<br>**Firefox Tab 1:** Kontrol buzzer kembali hijau **`AKTIF`** (sistem pulih). |
| **3. Skenario 1: Verifikasi Blokir** | **CyberOps VM** (`~`) | `./demo_s1.sh` | **Terminal:** Serangan yang sama kini ditolak **`HTTP/1.1 401 Unauthorized`** (`Unauthorized: actuator token required`).<br>**Firefox Tab 1:** Kontrol buzzer tetap hijau **`AKTIF`**.<br>**Firefox Tab 2 (Kibana):** Ketik filter `"buzzer.json" AND "401"` lalu klik **Refresh** untuk menunjukkan penolakan tercatat di SIEM. |
| **4. Skenario 2: DoS & Payload Flood** | **CyberOps VM** (`~`) | `./demo_s2.sh` | **Terminal:** Request awal lolos (`HTTP 200`) lalu tertahan **`HTTP 429`**, dan pengiriman payload 200KB ditolak **`HTTP/1.1 413 Request Entity Too Large`**.<br>**Firefox Tab 2 (Kibana):** Tunggu $\pm 15$ detik, ketik filter `"429" OR "413"` lalu klik **Refresh** untuk menunjukkan lonjakan histogram & log penolakan. |
| **5. Skenario 3: Recon & SSH Brute-Force** | **CyberOps VM** (`~`) | `./demo_s3.sh` | **Terminal:** `nmap` menunjukkan port `22` & `3000` **`filtered`** (UFW), `/api/debug/env` ditolak **`HTTP/1.1 403 Forbidden`**, dan SSH port `2222` terblokir Fail2ban pada percobaan ke-4.<br>**Firefox Tab 2 (Kibana):** Ketik `"403" AND "debug"` (terlihat log Zeek + alert Snort `GPL WEB_SERVER 403 Forbidden`) lalu `"2222" AND "192.168.14.5"` untuk menunjukkan deteksi koneksi SSH berulang. |

---

## 4. Prosedur Reset Cepat Jika Perlu Mengulang Reset

Apabila Anda perlu mengulang simulasi dari awal (misalnya saat latihan sebelum tampil atau jika diminta mengulang salah satu tahap saat sesi tanya jawab):

1. **Di Ubuntu Server (`~`):** Jalankan **`./mode_serang.sh`** (otomatis membuka blokir Fail2ban, mengembalikan konfigurasi Nginx rentan, dan menyalakan ulang Node.js).
2. **Di Security Onion (`~` — Opsional jika ingin mengosongkan grafik Kibana):**

   ```bash
   for idx in $(curl -s "http://localhost:9200/_cat/indices?h=index" | grep "logstash-import-"); do curl -s -X DELETE "http://localhost:9200/$idx" > /dev/null; done
   ```

3. **Di Firefox CyberOps VM:** Klik **Refresh** pada Tab 1 Dashboard PiRoTech (`http://192.168.14.5/`) hingga indikator **Silent Buzzer** kembali hijau **`AKTIF`**.
