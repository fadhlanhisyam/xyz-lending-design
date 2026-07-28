# 01 - High Level Design

> **Tugas 1:** Buatlah high level design architecture atas project mobile apps ini.

## 1.1 Tujuan & Lingkup

Dokumen ini menjelaskan komponen utama sistem, cara komponen saling berhubungan, dan pihak ketiga yang dipakai. Detail data dan endpoint ada di dokumen 02 dan 03.

Di dalam lingkup: aplikasi mobile nasabah, backend pendukung, verifikasi identitas, pengajuan pinjaman, pencairan, dan pembayaran cicilan.

Di luar lingkup: backoffice tim kredit, top-up pinjaman, dan penagihan lapangan.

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
    LOAN --> BUR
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

## 1.3 Komponen

| Komponen | Tanggung jawab |
|---|---|
| **Mobile App** | Antarmuka nasabah, simpan token dengan aman, prompt biometrik |
| **API Gateway** | Satu pintu masuk: cek token, batasi jumlah request, catat log |
| **Modul Auth** | Registrasi, OTP, login password & biometrik, kelola sesi |
| **Modul KYC** | Terima foto KTP & selfie, kirim ke vendor, simpan hasil verifikasi |
| **Modul Loan** | Simulasi, validasi aturan bisnis, keputusan kredit, jadwal cicilan |
| **Modul Payment** | Pencairan ke rekening nasabah, buat virtual account, catat pembayaran |
| **Modul Notification** | Kirim email, SMS, dan push notification |
| **Job Queue** | Menjalankan proses yang lambat di belakang layar (scoring, notifikasi, tagihan harian) |
| **PostgreSQL** | Semua data transaksional, butuh jaminan konsistensi karena menyangkut uang |
| **Object Storage** | Foto KTP dan selfie, terenkripsi, diakses lewat tautan berumur pendek |

## 1.4 Keputusan Arsitektur

| Keputusan | Alasan |
|---|---|
| **Satu aplikasi backend dengan modul terpisah**, bukan microservices | Tim kecil dan produk baru. Batas modul sudah rapi, jadi mudah dipecah nanti kalau volume naik. Microservices sejak awal hanya menambah beban operasional |
| **PostgreSQL** untuk semua data utama | Menyangkut uang, jadi butuh transaksi yang konsisten |
| **Job queue** untuk scoring dan notifikasi | Panggilan ke biro kredit bisa lambat. Nasabah tidak boleh disuruh menunggu dengan koneksi menggantung |
| **Aplikasi mobile lintas platform** (satu codebase) | Satu tim untuk Android dan iOS, biometrik tetap didukung |
| **Biometrik pakai pasangan kunci**, bukan menyimpan data sidik jari | Data biometrik tidak pernah keluar dari perangkat |
| **Foto KTP di object storage**, bukan di database | Ukuran besar, database jadi lambat kalau dijejali file |

## 1.5 Keamanan

- Semua komunikasi lewat HTTPS/TLS.
- Password disimpan sebagai hash, bukan teks asli. Salah 5 kali, akun dikunci sementara.
- Token login berumur pendek dan diikat ke perangkat yang terdaftar.
- Data biometrik tidak dikirim ke server. Server hanya menyimpan kunci publik dan memverifikasi tanda tangan.
- NIK dan nomor rekening dienkripsi, ditampilkan dengan masking.
- Foto KTP dan selfie diakses lewat tautan bertanda tangan yang berumur beberapa menit.
- Setiap perintah pencairan memakai **idempotency key** agar tidak terjadi transfer dua kali saat sistem mencoba ulang.
- Semua perubahan status pinjaman dicatat sebagai jejak audit.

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
