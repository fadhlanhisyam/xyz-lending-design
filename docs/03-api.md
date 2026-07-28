# 03 - Detail Design API

> **Tugas 3:** Buatlah detail design untuk API dengan menggunakan tools design seperti UML, ERD, flowchart, dsb.

## 3.1 Konvensi

| Aspek | Ketentuan |
|---|---|
| Base URL | `https://api.xyz.co.id/v1` |
| Format | JSON |
| Autentikasi | Header `Authorization: Bearer <token>` |
| Bentuk respons | Selalu ada `success`, lalu `data` atau `error` |
| Uang | Angka bulat rupiah, tanpa desimal |
| Waktu | Format ISO-8601 |

Contoh respons gagal:

```json
{
  "success": false,
  "error": {
    "code": "LOAN_ACTIVE_EXISTS",
    "message": "Anda masih memiliki pinjaman berjalan."
  }
}
```

## 3.2 Daftar Endpoint

### Autentikasi

| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/auth/register` | Daftar akun, kirim OTP ke email & SMS |
| POST | `/auth/verify-otp` | Verifikasi OTP, kembalikan token |
| POST | `/auth/login` | Login dengan password |
| POST | `/auth/biometric/enroll` | Daftarkan kunci publik perangkat |
| POST | `/auth/biometric/login` | Login dengan tanda tangan biometrik |

### Profil & Verifikasi Identitas

| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/me` | Data nasabah dan status verifikasi |
| PUT | `/me/profile` | Simpan data diri dan rekening |
| POST | `/kyc/documents` | Unggah foto KTP atau selfie |
| POST | `/kyc/submit` | Kirim untuk diverifikasi |
| GET | `/kyc/status` | Status verifikasi dan alasan bila gagal |

### Pinjaman

| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/dashboard` | Sisa hutang dan tagihan bulan ini |
| POST | `/loans/simulate` | Hitung cicilan, tidak menyimpan data |
| POST | `/loan-applications` | Ajukan pinjaman |
| GET | `/loan-applications/{id}` | Status pengajuan |
| POST | `/loan-applications/{id}/accept` | Setujui penawaran dan tanda tangan |
| GET | `/loans/{id}/installments` | Jadwal cicilan |

### Pembayaran & Notifikasi

| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/payments` | Buat virtual account untuk bayar cicilan |
| GET | `/payments/{id}` | Status pembayaran |
| GET | `/notifications` | Daftar notifikasi |
| POST | `/webhooks/payment` | Dipanggil payment gateway saat pembayaran masuk |

---

## 3.3 Sequence Diagram: Registrasi & Verifikasi Identitas

```mermaid
sequenceDiagram
    autonumber
    actor U as Nasabah
    participant M as Mobile App
    participant B as Backend
    participant V as Vendor e-KYC
    participant N as Notifikasi

    U->>M: Isi email, no. telepon, password
    M->>B: POST /auth/register
    B->>N: Kirim OTP
    N-->>U: Kode OTP lewat SMS & email
    B-->>M: 201 Created

    U->>M: Masukkan OTP
    M->>B: POST /auth/verify-otp
    B-->>M: 200 { token }

    U->>M: Isi data diri
    M->>B: PUT /me/profile

    U->>M: Foto KTP dan selfie
    M->>B: POST /kyc/documents
    M->>B: POST /kyc/submit
    B->>V: Cek KTP dan kecocokan wajah
    V-->>B: Hasil verifikasi

    alt Lolos
        B->>B: kyc_status = VERIFIED
        B->>N: Notifikasi akun aktif
    else Gagal
        B->>B: kyc_status = REJECTED + alasan
        B->>N: Notifikasi perbaikan data
    end
    B-->>M: 200 { kyc_status }
```

## 3.4 Sequence Diagram: Pengajuan sampai Pencairan

```mermaid
sequenceDiagram
    autonumber
    actor U as Nasabah
    participant M as Mobile App
    participant B as Backend
    participant Q as Job Queue
    participant C as Biro Kredit
    participant BK as Bank Partner
    participant N as Notifikasi

    U->>M: Atur nominal dan tenor
    M->>B: POST /loans/simulate
    B-->>M: 200 { cicilan per bulan, total }

    U->>M: Ajukan pinjaman
    M->>B: POST /loan-applications
    B->>B: Validasi aturan bisnis BR-1 s/d BR-4

    alt Masih ada pinjaman berjalan
        B-->>M: 409 LOAN_ACTIVE_EXISTS
    else Lolos validasi
        B->>B: Simpan, status SUBMITTED
        B->>Q: Kirim ke antrean penilaian
        B-->>M: 202 { application_id }

        Q->>C: Tarik riwayat kredit
        C-->>Q: Data riwayat
        Q->>Q: Hitung skor dan keputusan

        alt Diterima
            Q->>B: status APPROVED + penawaran
            Q->>N: Kirim notifikasi
            N-->>U: Email + SMS "Pengajuan disetujui"
            U->>M: Setuju dan tanda tangan
            M->>B: POST /loan-applications/{id}/accept
            B->>BK: Perintah transfer
            BK-->>B: Berhasil
            B->>B: Buat pinjaman ACTIVE + jadwal cicilan
            B->>N: Notifikasi dana cair
            N-->>U: Email + SMS
        else Ditolak
            Q->>B: status REJECTED + alasan
            Q->>N: Kirim notifikasi
            N-->>U: Email + SMS "Pengajuan belum disetujui"
        end
    end
```

## 3.5 Flowchart Validasi Pengajuan

```mermaid
flowchart TD
    A(["POST /loan-applications"]) --> B{"Token valid?"}
    B -->|"Tidak"| E1["401 Unauthorized"]
    B -->|"Ya"| C{"Verifikasi identitas lolos?"}
    C -->|"Tidak"| E2["422 KYC_NOT_VERIFIED"]
    C -->|"Ya"| D{"Ada pinjaman atau<br/>pengajuan berjalan?"}
    D -->|"Ya"| E3["409 LOAN_ACTIVE_EXISTS"]
    D -->|"Tidak"| F{"Nominal 1 juta<br/>sampai 12 juta?"}
    F -->|"Tidak"| E4["422 AMOUNT_OUT_OF_RANGE"]
    F -->|"Ya"| G{"Tenor 3, 6, atau 12 bulan?"}
    G -->|"Tidak"| E5["422 TENOR_NOT_ALLOWED"]
    G -->|"Ya"| H["Simpan pengajuan<br/>status SUBMITTED"]
    H --> I["Kirim ke antrean penilaian"]
    I --> J(["202 Accepted"])
```

## 3.6 Status Pengajuan & Pinjaman

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED: nasabah mengajukan
    SUBMITTED --> PROCESSING: masuk penilaian
    PROCESSING --> APPROVED: skor memenuhi
    PROCESSING --> REJECTED: skor tidak memenuhi
    APPROVED --> ACTIVE: penawaran disetujui, dana cair
    ACTIVE --> OVERDUE: melewati jatuh tempo
    OVERDUE --> ACTIVE: tunggakan dibayar
    ACTIVE --> PAID_OFF: semua cicilan lunas
    REJECTED --> [*]
    PAID_OFF --> [*]
```

Status yang **memblokir** pengajuan baru (BR-3): `SUBMITTED`, `PROCESSING`, `APPROVED`, `ACTIVE`, `OVERDUE`.

## 3.7 Contoh Request & Response

### Ajukan pinjaman

```json
// POST /loan-applications
{
  "amount": 8000000,
  "tenor_months": 6,
  "purpose": "MODAL_USAHA"
}
```

```json
// 202 Accepted
{
  "success": true,
  "data": {
    "application_id": "7c1d9e4a",
    "status": "SUBMITTED",
    "estimasi_keputusan_detik": 120
  }
}
```

### Beranda (sisa hutang & tagihan)

```json
// GET /dashboard
{
  "success": true,
  "data": {
    "punya_pinjaman_aktif": true,
    "boleh_ajukan": false,
    "pinjaman": {
      "loan_number": "LN-000032",
      "sisa_hutang": 4200000,
      "cicilan_terbayar": 3,
      "total_cicilan": 6
    },
    "tagihan_bulan_ini": {
      "cicilan_ke": 4,
      "jatuh_tempo": "2026-08-05",
      "nominal": 1400000,
      "status": "UPCOMING"
    }
  }
}
```

## 3.8 Daftar Error

| HTTP | Kode | Arti |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Data yang dikirim tidak lengkap atau salah format |
| 401 | `UNAUTHORIZED` | Token tidak ada atau kedaluwarsa |
| 409 | `LOAN_ACTIVE_EXISTS` | Masih ada pinjaman atau pengajuan berjalan |
| 422 | `KYC_NOT_VERIFIED` | Verifikasi identitas belum lolos |
| 422 | `AMOUNT_OUT_OF_RANGE` | Nominal di luar Rp 1 juta - Rp 12 juta |
| 422 | `TENOR_NOT_ALLOWED` | Tenor bukan 3, 6, atau 12 bulan |
| 429 | `RATE_LIMIT_EXCEEDED` | Terlalu banyak permintaan |
| 503 | `UPSTREAM_UNAVAILABLE` | Vendor atau bank sedang gangguan |

> **Kenapa 409 dan 422 dibedakan:** 409 berarti bentrok dengan keadaan sekarang (masih ada pinjaman berjalan), sedangkan 422 berarti permintaannya sendiri melanggar aturan (nominal di luar plafon).
