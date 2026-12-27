# Sistem Penangkap Prospek (Lead Capture) & Notifikasi Instan — n8n

Proyek otomasi alur kerja (*workflow automation*) menggunakan **n8n** untuk menangkap data prospek dari formulir, merapikan format data secara otomatis, menyimpannya ke **Google Sheets**, dan mengirimkan notifikasi *real-time* ke **Telegram** lengkap dengan tautan klik-untuk-chat WhatsApp.

---

## Masalah yang Diselesaikan
* Data dari formulir pendaftaran sering terlambat ditindaklanjuti karena admin harus mengecek spreadsheet secara manual.
* Format nomor telepon dari calon pelanggan sering tidak seragam (diawali `08`, mengandung spasi, atau tanda strip) sehingga memperlambat proses *follow-up*.

## Solusi Otomasi
Membangun *workflow* otomatis di n8n yang bekerja 24/7 begitu formulir dikirim:
1. Menerima input data prospek langsung dari formulir bawaan n8n.
2. Memberi cap waktu otomatis, menghapus spasi berlebih, dan menormalisasi nomor WhatsApp ke format internasional (`628...`).
3. Menambahkan baris baru ke spreadsheet Google Sheets tanpa menimpa data lama.
4. Mengirim pesan notifikasi instan ke Telegram lengkap dengan tautan `https://wa.me/628...` yang siap diklik.

---

## Alur Kerja (Nodes)

| Urutan | Nama Node di n8n | Tipe Node | Fungsi |
| :--- | :--- | :--- | :--- |
| 1 | `1. Form Prospek` | n8n Form Trigger | Menangkap input `Nama`, `Nomor WA`, dan `Kebutuhan`. |
| 2 | `2. Format Data & WA` | Edit Fields (Set) | Menambahkan `Tanggal` otomatis dan memformat nomor WA ke `628...`. |
| 3 | `3. Simpan ke Sheets` | Google Sheets (`append: sheet`) | Menyimpan data yang sudah rapi ke file **Data Prospek n8n**. |
| 4 | `4. Notif Telegram` | Telegram (`sendMessage: message`) | Mengirim notifikasi prospek baru beserta tautan WhatsApp ke Telegram. |

---

## Tampilan Workflow & Bukti Eksekusi

### 1. Canvas Workflow
![Canvas Workflow Lead Capture](./images/01-canvas-workflow-lead-capture.png)

### 2. Bukti Eksekusi Berhasil (`Succeeded`)
Semua *node* berjalan lancar dari awal hingga akhir tanpa error (waktu eksekusi ~2,8 detik):
![Bukti Eksekusi n8n](./images/02-executions-succeeded.png)

---

## Teknologi yang Digunakan
* **n8n** (Self-hosted)
* **Google Sheets API** (OAuth2 via Google Cloud Console)
* **Telegram Bot API**

---

## Struktur Repositori

```text
.
├── images/
│   ├── 01-canvas-workflow-lead-capture.png
│   └── 02-executions-succeeded.png
├── workflow/
│   └── lead-capture-sheets-telegram.json
└── README.md
