# PT. XYZ - Aplikasi Pinjaman Online

**Test Assessment - Solution Analyst** · Dokumen perancangan aplikasi mobile pinjaman online.

Semua diagram memakai Mermaid, jadi langsung ter-render di GitHub.

## Isi

| Dokumen | Menjawab tugas |
|---|---|
| [01 - High Level Design](docs/01-high-level-design.md) | Tugas 1: arsitektur tingkat tinggi |
| [02 - Screen Flow & ERD](docs/02-screen-flow-dan-erd.md) | Tugas 2: alur layar dan struktur data |
| [03 - Detail Design API](docs/03-api.md) | Tugas 3: endpoint, sequence, flowchart |
| [04 - Screen Behavior](docs/04-screen-behavior.md) | Tugas 4: perilaku tiap layar |

## Ringkasan Produk

Pinjaman tunai tanpa agunan lewat aplikasi mobile. Nasabah registrasi dengan KTP, mengajukan pinjaman, menerima keputusan otomatis, lalu membayar cicilan bulanan.

## Aturan Bisnis

| Kode | Aturan |
|---|---|
| BR-1 | Plafon Rp 1.000.000 - Rp 12.000.000 |
| BR-2 | Tenor 3, 6, atau 12 bulan (maksimal 1 tahun) |
| BR-3 | Satu nasabah hanya boleh punya **satu** pinjaman aktif atau satu pengajuan berjalan |
| BR-4 | Pengajuan hanya bisa dilakukan bila verifikasi identitas (KYC) sudah lolos |
| BR-5 | Hasil pengajuan (diterima/ditolak) dikirim lewat **email dan SMS** |
| BR-6 | Bunga flat 2% per bulan, cicilan tetap setiap bulan |

## Asumsi

1. Verifikasi identitas memakai vendor e-KYC pihak ketiga, tidak dibangun sendiri.
2. Keputusan pengajuan otomatis oleh sistem, dengan jalur review manual untuk kasus ragu.
3. Pencairan hanya ke rekening atas nama pemohon sendiri.
4. Pembayaran cicilan lewat virtual account.
5. Usia pemohon 21-55 tahun.
6. Backoffice untuk tim kredit ada, tapi di luar lingkup dokumen ini.
