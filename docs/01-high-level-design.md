# 01 - High Level Design

| | |
|---|---|
| Versi | 0.3 (draft) |
| Penyusun | Fadhlan Hisyam |
| Diperbarui | 29 Juli 2026 |

## 1.1 Tujuan & Lingkup

Dokumen ini menetapkan komponen utama sistem, hubungan antar komponen, dan integrasi ke pihak ketiga. Struktur data dan kontrak API dirinci di dokumen 02 dan 03.

**Di dalam lingkup:** aplikasi mobile nasabah, backend pendukung, verifikasi identitas, pengajuan pinjaman, pencairan, pembayaran cicilan.

**Di luar lingkup:** backoffice tim kredit, top-up pinjaman, penagihan lapangan, integrasi asuransi kredit.

## 1.2 Diagram Arsitektur

```mermaid
flowchart TB
    MA["Mobile App<br/>Android & iOS"]
    GW["API Gateway<br/>autentikasi, rate limit"]

    subgraph BE["Backend Application"]
        AUTH["Modul Auth<br/>login, OTP, biometrik"]
        KYC["Modul KYC<br/>verifikasi KTP & selfie"]
        LOAN["Modul Loan<br/>pengajuan, keputusan, cicilan"]
        PAY["Modul Payment<br/>pencairan & pembayaran"]
        NOTIF["Modul Notification<br/>email, SMS, push"]
    end

    Q["Job Queue<br/>proses scoring & notifikasi"]

    DB[("PostgreSQL<br/>data nasabah & pinjaman")]
    ST[("Object Storage<br/>foto KTP & selfie")]

    EKYC["Vendor e-KYC"]
    BUR["Biro Kredit"]
    PGW["Payment Gateway"]
    BANK["Bank Partner"]
    CH["Email & SMS Gateway"]

    MA -->|"HTTPS / REST"| GW
    GW --> AUTH
    GW --> KYC
    GW --> LOAN
    GW --> PAY

    LOAN --> Q
    Q --> LOAN
    Q --> NOTIF

    KYC --> EKYC
    Q --> BUR
    PAY --> PGW
    PAY --> BANK
    NOTIF --> CH

    AUTH --> DB
    KYC --> DB
    KYC --> ST
    LOAN --> DB
    PAY --> DB
    NOTIF --> DB
```

> Panggilan ke biro kredit dilakukan oleh job queue, bukan oleh modul Loan secara langsung, karena prosesnya asinkron.

## 1.3 Komponen

| Komponen | Tanggung jawab |
|---|---|
| Mobile App | Antarmuka nasabah, simpan token dengan aman, prompt biometrik |
| API Gateway | Satu pintu masuk: cek token, batasi jumlah request, catat log |
| Modul Auth | Registrasi, OTP, login password & biometrik, kelola sesi |
| Modul KYC | Terima foto KTP & selfie, kirim ke vendor, simpan hasil verifikasi |
| Modul Loan | Simulasi, validasi aturan bisnis, keputusan kredit, jadwal cicilan |
| Modul Payment | Pencairan ke rekening nasabah, buat virtual account, catat pembayaran |
| Modul Notification | Kirim email, SMS, dan push notification |
| Job Queue | Menjalankan proses lambat di belakang layar: scoring, notifikasi, tagihan harian |
| PostgreSQL | Semua data transaksional |
| Object Storage | Foto KTP dan selfie, terenkripsi, diakses lewat tautan berumur pendek |

## 1.4 Keputusan Arsitektur

| Keputusan | Alasan |
|---|---|
| Satu aplikasi backend dengan modul terpisah, bukan microservices | Tim kecil dan produk baru. Batas modul sudah dipisah, jadi bisa dipecah menyusul kalau volume naik |
| PostgreSQL untuk semua data utama | Menyangkut uang, butuh transaksi yang konsisten |
| Job queue untuk scoring dan notifikasi | Panggilan ke biro kredit bisa lambat, tidak boleh menahan koneksi nasabah |
| Aplikasi mobile lintas platform, satu codebase | Satu tim untuk Android dan iOS, biometrik tetap didukung |
| Biometrik memakai pasangan kunci, tidak menyimpan data sidik jari | Data biometrik tidak keluar dari perangkat |
| Foto KTP di object storage, bukan di database | Ukuran besar, memperlambat backup dan query |

### Yang masih saya pertimbangkan

- **Redis untuk cache dan penyimpanan OTP.** Belum saya masukkan diagram karena untuk volume awal, tabel biasa dengan TTL masih cukup. Kalau kebutuhan naik, ini komponen pertama yang ditambah.
- **Antrean apa yang dipakai.** Diagram menyebut "Job Queue" secara generik. Pilihan konkretnya (Redis-backed queue, RabbitMQ, atau SQS) sebaiknya ditentukan bersama tim engineering.
- **Read replica untuk PostgreSQL.** Belum diperlukan sekarang, tapi endpoint beranda adalah kandidat pertama yang akan diarahkan ke replica.

## 1.5 Keamanan

- Semua komunikasi lewat HTTPS/TLS.
- Password disimpan sebagai hash. Gagal 5 kali, akun dikunci sementara.
- Token login berumur pendek dan diikat ke perangkat terdaftar.
- Data biometrik tidak dikirim ke server. Server menyimpan kunci publik dan memverifikasi tanda tangan.
- NIK dan nomor rekening dienkripsi, ditampilkan dengan masking.
- Foto KTP dan selfie diakses lewat tautan bertanda tangan berumur beberapa menit.
- Setiap perintah pencairan memakai idempotency key.
- Semua perubahan status pinjaman dicatat sebagai jejak audit.

> **Belum dirancang:** deteksi perangkat ter-root dan aplikasi kloning. Ini kebutuhan nyata di aplikasi pinjaman, tapi pendekatannya bergantung pada SDK anti-fraud yang dipilih.

## 1.6 Alur Utama

```mermaid
flowchart LR
    A["Registrasi<br/>+ upload KTP"] --> B{"Verifikasi<br/>identitas"}
    B -->|"Gagal"| B2["Perbaiki data"]
    B -->|"Lolos"| C["Ajukan pinjaman"]
    C --> D{"Cek aturan:<br/>ada pinjaman berjalan?"}
    D -->|"Ada"| D2["Tolak di depan"]
    D -->|"Tidak ada"| E["Penilaian kredit"]
    E -->|"Ditolak"| F["Notifikasi<br/>email + SMS"]
    E -->|"Diterima"| G["Notifikasi<br/>email + SMS"]
    G --> H["Nasabah setuju<br/>+ tanda tangan"]
    H --> I["Dana cair"]
    I --> J["Cicilan bulanan"]
    J --> K["Lunas"]
```

## 1.7 Target Non-Fungsional

| Aspek | Target |
|---|---|
| Ketersediaan | 99,9% untuk fitur kritikal (login, beranda, pembayaran) |
| Kecepatan | Beranda tampil di bawah 2 detik pada jaringan 4G |
| Keputusan kredit | 90% pengajuan mendapat hasil dalam 2 menit |
| Perangkat | Android 8+ dan iOS 14+ |
| Pemulihan data | Backup harian, target pemulihan 1 jam |

> Angka target di atas usulan awal berdasarkan ekspektasi produk sejenis, perlu disepakati bersama tim engineering. Perkiraan volume trafik juga belum tersedia, sehingga rencana kapasitas belum bisa disusun.
