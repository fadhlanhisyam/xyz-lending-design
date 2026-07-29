# PT. XYZ - Aplikasi Pinjaman Online

Dokumen perancangan aplikasi mobile pinjaman online PT. XYZ.

| | |
|---|---|
| **Versi** | 0.3 (draft) |
| **Penyusun** | Fadhlan Hisyam - Solution Analyst |
| **Terakhir diperbarui** | 29 Juli 2026 |
| **Status** | Draft, menunggu review tim risk & engineering |

Diagram memakai Mermaid, ter-render langsung di GitHub.

## Isi

| Dokumen | Cakupan |
|---|---|
| [01 - High Level Design](docs/01-high-level-design.md) | Arsitektur, komponen, keputusan teknis |
| [02 - Screen Flow & ERD](docs/02-screen-flow-dan-erd.md) | Alur layar dan struktur data |
| [03 - Detail Design API](docs/03-api.md) | Endpoint dan flowchart proses |
| [04 - Screen Behavior](docs/04-screen-behavior.md) | Perilaku tiap layar |

## Ringkasan Produk

Pinjaman tunai tanpa agunan lewat aplikasi mobile. Nasabah registrasi dengan KTP, mengajukan pinjaman, menerima keputusan otomatis, lalu membayar cicilan bulanan.

## Aturan Bisnis

| Kode | Aturan |
|---|---|
| BR-1 | Plafon Rp 1.000.000 - Rp 12.000.000 |
| BR-2 | Tenor 3, 6, atau 12 bulan (maksimal 1 tahun) |
| BR-3 | Satu nasabah hanya boleh punya satu pinjaman aktif atau satu pengajuan berjalan |
| BR-4 | Pengajuan hanya bisa dilakukan bila verifikasi identitas (KYC) sudah lolos |
| BR-5 | Hasil pengajuan dikirim lewat email dan SMS |
| BR-6 | Bunga flat, cicilan tetap setiap bulan. Besaran menunggu ketetapan tim risk |
| BR-8 | Penawaran yang disetujui berlaku 24 jam sejak diterbitkan |

> BR-7 (batas maksimal pengajuan ulang setelah ditolak) dihapus dari draft ini, menunggu kebijakan cooling-off period dari tim risk.

## Asumsi

1. Verifikasi identitas memakai vendor e-KYC pihak ketiga, tidak dibangun sendiri.
2. Keputusan pengajuan otomatis oleh sistem, dengan jalur review manual untuk kasus ragu.
3. Pencairan hanya ke rekening atas nama pemohon sendiri.
4. Pembayaran cicilan lewat virtual account.
5. Usia pemohon 21-55 tahun. Angka ini asumsi saya, belum dikonfirmasi ke tim risk.
6. Backoffice untuk tim kredit ada, tapi di luar lingkup dokumen ini.

## Pertanyaan Terbuka

| # | Pertanyaan | Perlu jawaban dari |
|---|---|---|
| Q1 | Besaran bunga dan biaya admin: flat untuk semua nasabah, atau mengikuti skor risiko? | Tim risk & product |
| Q2 | Apakah plafon awal nasabah baru dibatasi lebih rendah dari Rp 12 juta? | Tim risk |
| Q3 | Denda keterlambatan: harian atau flat per cicilan? Belum saya rancang di dokumen ini | Tim risk & legal |
| Q4 | Vendor e-KYC mana yang dipakai? Ini menentukan bentuk integrasi di dokumen 03 | Tim engineering |
| Q5 | Apakah pelunasan dipercepat diizinkan, dan apakah ada potongan bunga? | Tim product |
| Q6 | Berapa lama nasabah harus menunggu untuk mengajukan ulang setelah ditolak? | Tim risk |
