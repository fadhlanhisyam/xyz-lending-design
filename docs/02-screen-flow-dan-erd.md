# 02 - Screen Flow & ERD

| | |
|---|---|
| Versi | 0.2 (draft) |
| Penyusun | Fadhlan Hisyam |
| Diperbarui | 29 Juli 2026 |

## 2.1 Daftar Layar

| ID | Layar |
|---|---|
| S-01 | Login |
| S-02 | Registrasi (data akun) |
| S-03 | Verifikasi OTP |
| S-04 | Data diri |
| S-05 | Upload KTP & selfie |
| S-06 | Status verifikasi |
| S-07 | Beranda |
| S-08 | Simulasi & pengajuan |
| S-09 | Ringkasan & persetujuan |
| S-10 | Status pengajuan |
| S-12 | Detail pinjaman & cicilan |
| S-13 | Pembayaran |
| S-14 | Notifikasi |
| S-15 | Profil (aktifkan biometrik) |

> S-11 (layar hasil pengajuan terpisah) digabung ke S-10, karena hasil diterima dan ditolak cukup ditampilkan sebagai kondisi berbeda pada satu layar. Nomor tidak digeser agar referensi di dokumen 04 tetap berlaku.

## 2.2 Screen Flow

```mermaid
flowchart TD
    S01["S-01 Login"] -->|"Belum punya akun"| S02["S-02 Registrasi"]
    S01 -->|"Biometrik atau password"| CEK{"Verifikasi sudah lolos?"}

    S02 --> S03["S-03 Verifikasi OTP"]
    S03 --> S04["S-04 Data diri"]
    S04 --> S05["S-05 Upload KTP & selfie"]
    S05 --> S06["S-06 Status verifikasi"]
    S06 -->|"Lolos"| S07
    S06 -->|"Gagal"| S05

    CEK -->|"Belum"| S06
    CEK -->|"Sudah"| S07["S-07 Beranda"]

    S07 --> ADA{"Punya pinjaman<br/>berjalan?"}
    ADA -->|"Ya"| S12["S-12 Detail pinjaman<br/>& cicilan"]
    ADA -->|"Tidak"| S08["S-08 Simulasi<br/>& pengajuan"]

    S08 --> S09["S-09 Ringkasan<br/>& persetujuan"]
    S09 --> S10["S-10 Status pengajuan"]
    S10 -->|"Diterima & disetujui"| S12
    S10 -->|"Ditolak"| S07

    S12 --> S13["S-13 Pembayaran"]
    S13 --> S12

    S07 --> S14["S-14 Notifikasi"]
    S07 --> S15["S-15 Profil"]
```

### Aturan navigasi

1. Semua layar setelah login butuh token yang valid. Token kedaluwarsa berarti kembali ke S-01.
2. Selama verifikasi identitas belum lolos, akses ke fitur pinjaman dialihkan ke S-06.
3. Tombol "Ajukan Pinjaman" di beranda dinonaktifkan bila masih ada pinjaman berjalan (BR-3).
4. Notifikasi email dan SMS memuat tautan yang langsung membuka S-10 atau S-12.

> Layar "Lupa Password" belum masuk daftar. Alurnya mirip verifikasi OTP, tapi perlu dipastikan dulu apakah reset password wajib disertai verifikasi ulang identitas.

---

## 2.3 ERD

```mermaid
erDiagram
    USERS ||--|| PROFILES : "memiliki"
    USERS ||--o{ DOCUMENTS : "mengunggah"
    USERS ||--o{ DEVICES : "mendaftarkan"
    USERS ||--o{ LOAN_APPLICATIONS : "mengajukan"
    USERS ||--o{ NOTIFICATIONS : "menerima"

    LOAN_APPLICATIONS ||--o| LOANS : "menjadi"
    LOANS ||--o{ INSTALLMENTS : "terdiri dari"
    LOANS ||--o{ PAYMENTS : "dibayar lewat"
    INSTALLMENTS ||--o{ PAYMENTS : "melunasi"

    USERS {
        uuid id PK
        string email UK
        string phone_number UK
        string password_hash
        enum kyc_status "PENDING|VERIFIED|REJECTED"
        timestamp created_at
    }

    PROFILES {
        uuid id PK
        uuid user_id FK
        string full_name
        string nik UK "terenkripsi"
        date birth_date
        string address
        decimal monthly_income
        string bank_account_number "rekening pencairan"
    }

    DOCUMENTS {
        uuid id PK
        uuid user_id FK
        enum doc_type "KTP|SELFIE"
        string storage_key "lokasi file"
        enum status "UPLOADED|VERIFIED|INVALID"
        timestamp uploaded_at
    }

    DEVICES {
        uuid id PK
        uuid user_id FK
        string device_id UK
        text biometric_public_key
        string push_token
        timestamp last_login_at
    }

    LOAN_APPLICATIONS {
        uuid id PK
        uuid user_id FK
        decimal amount "maks 12.000.000"
        int tenor_months "3|6|12"
        string purpose
        enum status "SUBMITTED|PROCESSING|APPROVED|REJECTED"
        string reject_reason
        timestamp submitted_at
        timestamp decided_at
    }

    LOANS {
        uuid id PK
        uuid user_id FK
        uuid application_id FK
        string loan_number UK
        decimal principal_amount
        decimal interest_rate
        int tenor_months
        decimal monthly_installment
        decimal outstanding_balance "sisa hutang"
        enum status "ACTIVE|OVERDUE|PAID_OFF"
        date maturity_date
        timestamp disbursed_at
    }

    INSTALLMENTS {
        uuid id PK
        uuid loan_id FK
        int installment_no
        date due_date
        decimal amount_due
        decimal amount_paid
        enum status "UPCOMING|PAID|OVERDUE"
        timestamp paid_at
    }

    PAYMENTS {
        uuid id PK
        uuid loan_id FK
        uuid installment_id FK
        string va_number
        decimal amount
        enum status "PENDING|PAID|EXPIRED"
        timestamp paid_at
    }

    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        enum channel "EMAIL|SMS|PUSH"
        string title
        text body
        enum status "SENT|FAILED"
        timestamp read_at
    }
```

### Catatan desain data

| Topik | Keputusan |
|---|---|
| Pengajuan dan pinjaman dipisah | Pengajuan belum tentu jadi pinjaman. Digabung berarti setiap pengajuan yang ditolak menghasilkan baris pinjaman yang tidak pernah cair |
| Cicilan dibuat saat pencairan | Seluruh jadwal dibuat sekaligus, sehingga tagihan bulanan tinggal dibaca |
| Sisa hutang disimpan sebagai kolom | Denormalisasi untuk kecepatan beranda. Dicek ulang job harian terhadap jumlah cicilan yang belum lunas |
| Nilai uang memakai decimal | Menghindari selisih pembulatan yang terjadi pada float |
| Satu pinjaman aktif | Divalidasi di backend dan dijaga unique index parsial di database |

### Yang belum lengkap

- **Tabel denda keterlambatan.** Belum ada, menunggu kebijakan denda (lihat Q3 di README). Kemungkinan berupa kolom tambahan di `INSTALLMENTS` atau tabel terpisah bila perhitungannya harian.
- **Alokasi pembayaran.** Sekarang `PAYMENTS` menunjuk langsung ke satu cicilan. Kalau nanti satu pembayaran boleh menutup beberapa cicilan sekaligus, perlu tabel perantara.
- **Riwayat perubahan status.** Belum dimodelkan sebagai tabel. Untuk kebutuhan audit sebaiknya ada, tapi bisa juga ditangani lewat log aplikasi. Perlu masukan tim compliance.
