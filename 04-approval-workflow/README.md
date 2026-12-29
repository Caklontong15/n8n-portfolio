# Sistem Persetujuan Otomatis (Approval Workflow) — n8n

Proyek otomasi alur kerja level menengah menggunakan **n8n** yang menerapkan konsep *human-in-the-loop*. Sistem ini menangani pengajuan (seperti pembelian barang atau cuti) secara *end-to-end*, mulai dari formulir pengajuan, persetujuan satu klik lewat tombol Telegram, pembaruan status otomatis di Google Sheets, hingga pengiriman email keputusan ke pengaju.

---

## Dampak Terukur (Business Impact)
* **Kecepatan persetujuan:** Memangkas proses bolak-balik chat/email konfirmasi manual menjadi satu klik langsung dari Telegram.
* **Transparansi & jejak audit:** Setiap pengajuan memiliki ID unik dan status yang selalu tersinkronisasi secara *real-time* (`Pending` → `Disetujui` / `Ditolak`) di Google Sheets.
* **Konsistensi komunikasi:** Mengurangi risiko pengaju lupa diberi kabar karena email balasan dikirim otomatis begitu keputusan diklik.

---

## Alur Kerja (Nodes)

| Urutan | Nama Node | Tipe Node | Fungsi |
| :--- | :--- | :--- | :--- |
| 1 | `1. Form Pengajuan` | n8n Form Trigger | Menangkap data pengajuan dari tim. |
| 2 | `2. Catat Pending` | Google Sheets (`Append`) | Menyimpan pengajuan dengan ID eksekusi unik dan status `Pending`. |
| 3 | `3. Kirim ke Atasan` | Telegram (`Send Message`) | Mengirim rincian pengajuan dengan tombol interaktif `Setujui` / `Tolak`. |
| 4 | `4. Tangkap Klik Tombol` | Telegram Trigger (`callback_query`) | Menerima respons klik tombol dari atasan. |
| 5 | `5. Cek Keputusan` | IF | Membagi alur berdasarkan prefix callback (`APPROVE_` vs `REJECT_`). |
| 6a/b | `Update Status Sheets` | Google Sheets (`Update`) | Memperbarui kolom `Status` di Google Sheets berdasarkan ID pengajuan. |
| 7a/b | `Email Keputusan` | Gmail (`Send`) | Mengirimkan notifikasi hasil keputusan secara otomatis ke email pengaju. |

---

## Tampilan Workflow & Bukti Eksekusi

### 1. Canvas Workflow
![Canvas Approval Workflow](./images/01-canvas-approval.png)

### 2. Tombol Interaktif di Telegram
![Tombol Telegram](./images/02-telegram-buttons.png)

### 3. Bukti Eksekusi Berhasil (`Succeeded`)
![Bukti Eksekusi](./images/03-executions-succeeded.png)

---

## Teknologi yang Digunakan
* **n8n** (Self-hosted)
* **Google Sheets API** & **Gmail API** (OAuth2 via Google Cloud Console)
* **Telegram Bot API** (Inline Keyboard & Callback Query)

---

**Dibuat oleh:**  
**Andri Juwira Anwar**  
*Automation Enthusiast & n8n Workflow Builder*
