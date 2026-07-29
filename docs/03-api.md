# 03 - Detail Design API

> **Tugas 3:** Buatlah detail design untuk API dengan menggunakan tools design seperti UML, ERD, flowchart, dsb.

Seluruh rancangan pada dokumen ini digambarkan memakai **flowchart**.

## 3.1 Konvensi

| Aspek          | Ketentuan                                      |
| -------------- | ---------------------------------------------- |
| Base URL       | `https://api.xyz.co.id/v1`                     |
| Format         | JSON                                           |
| Autentikasi    | Header `Authorization: Bearer <token>`         |
| Bentuk respons | Selalu ada `success`, lalu `data` atau `error` |
| Uang           | Angka bulat rupiah, tanpa desimal              |
| Waktu          | Format ISO-8601                                |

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

| Method | Endpoint                 | Deskripsi                             |
| ------ | ------------------------ | ------------------------------------- |
| POST   | `/auth/register`         | Daftar akun, kirim OTP ke email & SMS |
| POST   | `/auth/verify-otp`       | Verifikasi OTP, kembalikan token      |
| POST   | `/auth/login`            | Login dengan password                 |
| POST   | `/auth/biometric/enroll` | Daftarkan kunci publik perangkat      |
| POST   | `/auth/biometric/login`  | Login dengan tanda tangan biometrik   |

### Profil & Verifikasi Identitas

| Method | Endpoint         | Deskripsi                               |
| ------ | ---------------- | --------------------------------------- |
| GET    | `/me`            | Data nasabah dan status verifikasi      |
| PUT    | `/me/profile`    | Simpan data diri dan rekening           |
| POST   | `/kyc/documents` | Unggah foto KTP atau selfie             |
| POST   | `/kyc/submit`    | Kirim untuk diverifikasi                |
| GET    | `/kyc/status`    | Status verifikasi dan alasan bila gagal |

### Pinjaman

| Method | Endpoint                         | Deskripsi                            |
| ------ | -------------------------------- | ------------------------------------ |
| GET    | `/dashboard`                     | Sisa hutang dan tagihan bulan ini    |
| POST   | `/loans/simulate`                | Hitung cicilan, tidak menyimpan data |
| POST   | `/loan-applications`             | Ajukan pinjaman                      |
| GET    | `/loan-applications/{id}`        | Status pengajuan                     |
| POST   | `/loan-applications/{id}/accept` | Setujui penawaran dan tanda tangan   |
| GET    | `/loans/{id}/installments`       | Jadwal cicilan                       |

### Pembayaran & Notifikasi

| Method | Endpoint            | Deskripsi                                       |
| ------ | ------------------- | ----------------------------------------------- |
| POST   | `/payments`         | Buat virtual account untuk bayar cicilan        |
| GET    | `/payments/{id}`    | Status pembayaran                               |
| GET    | `/notifications`    | Daftar notifikasi                               |
| POST   | `/webhooks/payment` | Dipanggil payment gateway saat pembayaran masuk |

---

## 3.3 Flowchart: Registrasi & Verifikasi Identitas

```mermaid
flowchart TD
    A(["Nasabah buka aplikasi"]) --> B["POST /auth/register<br/>email, telepon, password"]
    B --> C["Backend simpan akun<br/>lalu kirim OTP via SMS & email"]
    C --> D["Nasabah masukkan OTP"]
    D --> E["POST /auth/verify-otp"]
    E --> F{"OTP benar?"}
    F -->|"Tidak, maks 3 kali"| G["422 OTP tidak valid<br/>minta kirim ulang"]
    G --> D
    F -->|"Ya"| H["200 kembalikan token"]
    H --> I["PUT /me/profile<br/>data diri & rekening"]
    I --> J["POST /kyc/documents<br/>unggah KTP lalu selfie"]
    J --> K["POST /kyc/submit"]
    K --> L["Backend kirim ke vendor e-KYC"]
    L --> M{"Hasil verifikasi"}
    M -->|"Cocok"| N["kyc_status = VERIFIED"]
    M -->|"Meragukan"| O["kyc_status = PENDING<br/>masuk review manual"]
    M -->|"Tidak cocok"| P["kyc_status = REJECTED<br/>simpan alasan"]
    O --> N
    O --> P
    N --> Q["Kirim notifikasi akun aktif"]
    P --> R["Kirim notifikasi perbaikan data"]
    Q --> S(["Nasabah bisa mengajukan pinjaman"])
    R --> T(["Nasabah perbaiki foto atau data"])
```

## 3.4 Flowchart: Login Password & Biometrik

```mermaid
flowchart TD
    A(["Buka aplikasi"]) --> B{"Biometrik sudah<br/>diaktifkan di perangkat ini?"}

    B -->|"Tidak"| C["POST /auth/login<br/>email & password"]
    C --> D{"Kredensial benar?"}
    D -->|"Tidak"| E{"Sudah gagal 5 kali?"}
    E -->|"Belum"| F["401 email atau password salah"]
    F --> C
    E -->|"Sudah"| G["423 akun dikunci 15 menit"]
    D -->|"Ya"| K

    B -->|"Ya"| H["Perangkat tampilkan<br/>prompt sidik jari / wajah"]
    H --> I{"Verifikasi perangkat lolos?"}
    I -->|"Batal atau gagal"| C
    I -->|"Lolos"| J["POST /auth/biometric/login<br/>kirim tanda tangan digital"]
    J --> J2{"Tanda tangan cocok dengan<br/>kunci publik tersimpan?"}
    J2 -->|"Tidak"| C
    J2 -->|"Ya"| K["200 kembalikan token"]

    K --> L{"kyc_status = VERIFIED?"}
    L -->|"Belum"| M(["Arahkan ke layar<br/>status verifikasi"])
    L -->|"Sudah"| N(["Arahkan ke beranda"])
```

> **Catatan:** data biometrik tidak pernah dikirim ke server. Perangkat menandatangani data acak dengan kunci privat yang tersimpan di dalam perangkat, dan server hanya memverifikasi tanda tangan itu memakai kunci publik.

## 3.5 Flowchart: Validasi Pengajuan Pinjaman

```mermaid
flowchart TD
    A(["POST /loan-applications"]) --> B{"Token valid?"}
    B -->|"Tidak"| E1["401 UNAUTHORIZED"]
    B -->|"Ya"| C{"Verifikasi identitas lolos?"}
    C -->|"Tidak"| E2["422 KYC_NOT_VERIFIED"]
    C -->|"Ya"| D{"Usia 21 sampai 55 tahun?"}
    D -->|"Tidak"| E3["422 AGE_NOT_ELIGIBLE"]
    D -->|"Ya"| F{"Ada pinjaman atau<br/>pengajuan berjalan?"}
    F -->|"Ada"| E4["409 LOAN_ACTIVE_EXISTS"]
    F -->|"Tidak ada"| G{"Nominal antara<br/>1 juta dan 12 juta?"}
    G -->|"Tidak"| E5["422 AMOUNT_OUT_OF_RANGE"]
    G -->|"Ya"| H{"Tenor 3, 6, atau 12 bulan?"}
    H -->|"Tidak"| E6["422 TENOR_NOT_ALLOWED"]
    H -->|"Ya"| I{"Rekening pencairan<br/>atas nama pemohon?"}
    I -->|"Tidak"| E7["422 BANK_ACCOUNT_INVALID"]
    I -->|"Ya"| J["Simpan pengajuan<br/>status SUBMITTED"]
    J --> K["Kirim ke antrean penilaian"]
    K --> L(["202 ACCEPTED"])
```

> Pengecekan disusun dari yang paling murah ke yang paling detail, sehingga permintaan yang jelas tidak layak ditolak lebih awal tanpa membebani sistem.

## 3.6 Flowchart: Penilaian Kredit sampai Pencairan

```mermaid
flowchart TD
    A(["Pengajuan masuk antrean"]) --> B["status PROCESSING"]
    B --> C["Tarik riwayat kredit<br/>dari biro kredit"]
    C --> D{"Biro kredit merespons?"}
    D -->|"Gangguan"| D2["Coba ulang maks 3 kali,<br/>lalu alihkan ke review manual"]
    D2 --> E
    D -->|"Ya"| E["Hitung skor kredit"]
    E --> F{"Keputusan"}

    F -->|"Ditolak"| G["status REJECTED<br/>simpan alasan"]
    G --> H["Kirim notifikasi email + SMS"]
    H --> I(["Nasabah boleh mengajukan lagi<br/>setelah masa tunggu"])

    F -->|"Diterima"| J["status APPROVED<br/>terbitkan penawaran"]
    J --> K["Kirim notifikasi email + SMS"]
    K --> L{"Nasabah setuju<br/>dalam 24 jam?"}
    L -->|"Tidak"| M["Penawaran hangus"]
    M --> I
    L -->|"Ya"| N["POST /loan-applications/{id}/accept<br/>dengan tanda tangan digital"]
    N --> O["Kirim perintah transfer ke bank<br/>disertai idempotency key"]
    O --> P{"Transfer berhasil?"}
    P -->|"Gagal"| Q["Coba ulang maks 3 kali"]
    Q --> R(["Hubungi nasabah,<br/>periksa data rekening"])
    P -->|"Berhasil"| S["Buat pinjaman status ACTIVE<br/>dan seluruh jadwal cicilan"]
    S --> T["Kirim notifikasi dana cair"]
    T --> U(["Pinjaman berjalan"])
```

## 3.7 Flowchart: Pembayaran Cicilan

```mermaid
flowchart TD
    A(["Nasabah pilih bayar"]) --> B["POST /payments<br/>loan_id, nominal, bank"]
    B --> C["Backend minta virtual account<br/>ke payment gateway"]
    C --> D["201 kembalikan nomor VA<br/>dan masa berlaku"]
    D --> E{"Nasabah transfer<br/>sebelum kedaluwarsa?"}
    E -->|"Tidak"| F["VA hangus,<br/>nasabah buat VA baru"]
    F --> B
    E -->|"Ya"| G["Payment gateway memanggil<br/>POST /webhooks/payment"]
    G --> H{"Tanda tangan webhook valid<br/>dan event belum pernah diproses?"}
    H -->|"Tidak"| I["Tolak dan catat sebagai<br/>percobaan mencurigakan"]
    H -->|"Ya"| J["Catat pembayaran<br/>status PAID"]
    J --> K{"Nominal menutupi<br/>tagihan cicilan?"}
    K -->|"Tidak"| L["Catat sebagai pembayaran sebagian,<br/>tampilkan sisa tagihan"]
    K -->|"Ya"| M["Tandai cicilan lunas,<br/>kurangi sisa hutang"]
    M --> N{"Semua cicilan lunas?"}
    N -->|"Belum"| O["Kirim notifikasi<br/>pembayaran diterima"]
    N -->|"Sudah"| P["status pinjaman PAID_OFF"]
    P --> Q["Kirim notifikasi pinjaman lunas"]
    Q --> R(["Nasabah boleh mengajukan<br/>pinjaman baru"])
    L --> O
    O --> S(["Pinjaman tetap berjalan"])
```

## 3.8 Flowchart: Perubahan Status

```mermaid
flowchart LR
    A(["Mulai"]) --> B["SUBMITTED"]
    B --> C["PROCESSING"]
    C --> D{"Hasil penilaian"}
    D -->|"Tidak memenuhi"| E["REJECTED"]
    D -->|"Memenuhi"| F["APPROVED"]
    F -->|"Disetujui nasabah<br/>dan dana cair"| G["ACTIVE"]
    F -->|"Lewat 24 jam"| E
    G -->|"Lewat jatuh tempo"| H["OVERDUE"]
    H -->|"Tunggakan dibayar"| G
    G -->|"Semua cicilan lunas"| I["PAID_OFF"]
    E --> J(["Selesai"])
    I --> J
```

Status yang **memblokir** pengajuan baru sesuai BR-3: `SUBMITTED`, `PROCESSING`, `APPROVED`, `ACTIVE`, dan `OVERDUE`. Pada status `REJECTED` dan `PAID_OFF`, nasabah kembali diperbolehkan mengajukan.

---

## 3.9 Contoh Request & Response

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

## 3.10 Daftar Error

| HTTP | Kode                   | Arti                                               |
| ---- | ---------------------- | -------------------------------------------------- |
| 400  | `VALIDATION_ERROR`     | Data yang dikirim tidak lengkap atau salah format  |
| 401  | `UNAUTHORIZED`         | Token tidak ada atau kedaluwarsa                   |
| 409  | `LOAN_ACTIVE_EXISTS`   | Masih ada pinjaman atau pengajuan berjalan         |
| 422  | `KYC_NOT_VERIFIED`     | Verifikasi identitas belum lolos                   |
| 422  | `AMOUNT_OUT_OF_RANGE`  | Nominal di luar Rp 1 juta - Rp 12 juta             |
| 422  | `TENOR_NOT_ALLOWED`    | Tenor bukan 3, 6, atau 12 bulan                    |
| 423  | `ACCOUNT_LOCKED`       | Akun dikunci sementara karena gagal login berulang |
| 429  | `RATE_LIMIT_EXCEEDED`  | Terlalu banyak permintaan                          |
| 503  | `UPSTREAM_UNAVAILABLE` | Vendor atau bank sedang gangguan                   |

> **Kenapa 409 dan 422 dibedakan:** 409 berarti bentrok dengan keadaan sekarang (masih ada pinjaman berjalan), sedangkan 422 berarti permintaannya sendiri melanggar aturan (nominal di luar plafon).
