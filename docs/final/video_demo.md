# Video Demo Purple Team Loop — PiRoTech IoT (Kelompok 14)

**Mata Kuliah:** TEK1314 — Keamanan Siber (D4 Teknologi Rekayasa Komputer, Sekolah Vokasi IPB)  
**Kelompok:** Kelompok 14 (Kelas B)  
**Topik:** Pengujian Keamanan & Penanganan Insiden Sistem Monitoring IoT PiRoTech (*Smart Plastic Pyrolysis Monitoring*)

---

## Tautan Video Demo

> **Tonton / Unduh Video Demo (Google Drive):**  
> **[https://drive.google.com/drive/folders/14I_mGyTl7rS5E-rn4XvzkioWNGtEzNQK?usp=sharing](https://drive.google.com/drive/folders/14I_mGyTl7rS5E-rn4XvzkioWNGtEzNQK?usp=sharing)**

*Catatan: Berkas video rekaman resolusi penuh (~400 MB) diunggah melalui Google Drive agar kualitas tampilan terminal, Wireshark, Dashboard PiRoTech, dan Kibana tetap tajam serta tidak melebihi batas ukuran berkas GitHub (100 MB).*

---

## Ringkasan Alur Demonstrasi pada Video

Video demo memperlihatkan siklus utuh **Purple Team Loop** (*Attack Execution* → *SIEM Detection* → *Containment & Remediation* → *Verification*) pada infrastruktur replika lab terisolasi (`192.168.14.0/24`) tanpa menyentuh sistem produksi Mitra:

| Tahap | Skenario & Aksi | Bukti Visual yang Ditampilkan |
| :---: | :--- | :--- |
| **1** | **Skenario 1 (*Before*) — Manipulasi Buzzer (`./demo_s1.sh`)** | `PUT /control/buzzer.json` tanpa token menghasilkan `HTTP/1.1 200 OK`, tombol **Silent Buzzer** berubah merah **`SILENT`**, dan tercatat di Kibana (`status_code: 200`). |
| **2** | **Mitigasi Cepat (`./mode_kebal.sh`)** | Aktivasi validasi header `X-Actuator-Token` di Nginx (`1.28.3`) dan `ENFORCE_ACTUATOR_TOKEN=true` di Node.js; indikator **Silent Buzzer** pulih kembali hijau **`AKTIF`**. |
| **3** | **Skenario 1 (*After*) — Uji Ulang Pasca-Mitigasi (`./demo_s1.sh`)** | Permintaan `PUT` yang sama kini ditolak **`HTTP/1.1 401 Unauthorized`**, buzzer tetap **`AKTIF`**, dan penolakan `401` tercatat di Kibana. |
| **4** | **Skenario 2 — HTTP Flood & Payload 200 KB (`./demo_s2.sh`)** | Banjir 15× request ke `/api/auth/lookup` ditahan **`HTTP 429`**, payload `200 KB` ke `/sensor_data.json` ditolak **`HTTP 413`**, dan lonjakan anomali terdeteksi di Kibana (`"429" OR "413"`). |
| **5** | **Skenario 3 — Recon, Debug Leak & SSH Brute-Force (`./demo_s3.sh`)** | Nmap memastikan port `22` & `3000` **`filtered`** (UFW), `/api/debug/env` ditolak **`HTTP 403 Forbidden`** + memicu Alert Snort (`sid: 2101201`), serta brute-force SSH `2222` diblokir otomatis oleh Fail2ban. |

Panduan rinci perintah dan skrip otomatisasi yang dijalankan pada video terdokumentasi di [`docs/live_demo_guide.md`](../live_demo_guide.md) dan [`docs/purple-team-log.md`](../purple-team-log.md).
