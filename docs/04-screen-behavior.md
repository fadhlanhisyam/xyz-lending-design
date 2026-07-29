# 04 - Screen Behavior

| | |
|---|---|
| Versi | 0.2 (draft) |
| Penyusun | Fadhlan Hisyam |
| Diperbarui | 29 Juli 2026 |

Setiap layar dijelaskan dengan pola: elemen, validasi, aksi, dan kondisi tidak ideal. Nomor layar mengikuti dokumen 02.

Semua layar mengikuti empat kondisi dasar: sedang memuat, berhasil, kosong, dan gagal (dengan tombol coba lagi). Bila tidak ada koneksi, muncul banner dan tombol yang butuh jaringan dinonaktifkan.

---

## S-01 Login

| Aspek | Detail |
|---|---|
| Elemen | Input email atau nomor telepon, input password, tombol Masuk, ikon biometrik (hanya muncul bila sudah diaktifkan di perangkat ini), tautan Lupa Password dan Daftar |
| Validasi | Tombol Masuk nonaktif sampai kedua field terisi |
| Biometrik | Prompt sidik jari atau wajah muncul otomatis saat layar dibuka. Bila dibatalkan, jatuh ke login password |
| Aksi | Berhasil masuk lalu diarahkan ke beranda, atau ke layar status verifikasi bila KYC belum lolos |
| Kondisi tidak ideal | Salah 5 kali, akun dikunci 15 menit dengan hitung mundur. Pesan error tetap "email atau password salah", tidak menyebut email mana yang terdaftar |

---

## S-02 & S-03 Registrasi dan OTP

| Aspek | Detail |
|---|---|
| Elemen S-02 | Nama, email, nomor telepon, password, konfirmasi password, centang persetujuan syarat dan kebijakan privasi |
| Validasi | Email harus format benar dan belum terdaftar. Password minimal 8 karakter dengan huruf dan angka. Konfirmasi harus sama |
| Elemen S-03 | 6 kotak OTP yang berpindah otomatis, hitung mundur 5 menit, tombol kirim ulang aktif setelah 60 detik |
| Kondisi tidak ideal | Salah 3 kali, OTP dibatalkan dan harus minta ulang. Bila email sudah terdaftar, tawarkan langsung menuju login |

> Batas jumlah permintaan kirim ulang OTP per hari belum ditentukan. Perlu masukan tim operasional karena menyangkut biaya SMS.

---

## S-04 Data Diri

| Aspek | Detail |
|---|---|
| Elemen | NIK, nama lengkap, tanggal lahir, alamat, penghasilan bulanan, nomor rekening untuk pencairan |
| Validasi | NIK tepat 16 angka dan belum dipakai akun lain. Usia harus 21 sampai 55 tahun. Rekening harus atas nama pemohon sendiri |
| Perilaku | Form dibagi beberapa bagian dengan penanda langkah. Isian tersimpan otomatis, jadi bisa dilanjutkan bila nasabah keluar di tengah jalan |

> Verifikasi nama pemilik rekening perlu pengecekan ke bank. Belum jelas apakah payment gateway yang dipakai menyediakan fitur ini, atau perlu integrasi terpisah.

---

## S-05 Upload KTP & Selfie

| Aspek | Detail |
|---|---|
| Elemen | Panduan bingkai KTP, tombol kamera, contoh foto benar dan salah, pratinjau dengan tombol ambil ulang |
| Validasi | Format JPG atau PNG, maksimal 5 MB. Foto dikompresi sebelum diunggah |
| Perilaku | Ada progress bar saat mengunggah dan percobaan ulang otomatis bila gagal. Untuk selfie, tombol jepret aktif hanya saat wajah pas di bingkai |
| Kondisi tidak ideal | Bila foto buram, terpotong, atau kena silau, tolak dengan alasan spesifik. Izin kamera ditolak, tampilkan penjelasan dan pintasan ke pengaturan |

---

## S-06 Status Verifikasi

| Aspek | Detail |
|---|---|
| Perilaku | Tiga tampilan. **Menunggu**: ilustrasi dan estimasi waktu, status diperiksa ulang tiap 30 detik. **Lolos**: animasi berhasil lalu otomatis ke beranda. **Gagal**: alasan spesifik dan tombol perbaiki data |
| Kondisi tidak ideal | Gagal 3 kali berarti diarahkan ke layanan pelanggan |

---

## S-07 Beranda

Layar dengan kondisi paling banyak, dan tempat aturan BR-3 terlihat langsung oleh nasabah.

| Kondisi | Yang ditampilkan | Tombol utama |
|---|---|---|
| Belum punya pinjaman | Limit tersedia Rp 12.000.000 | **Ajukan Pinjaman**, aktif |
| Pengajuan sedang diproses | Penanda tahap proses dan estimasi waktu | **Lihat Status**, tombol ajukan disembunyikan |
| Punya pinjaman aktif | Sisa hutang, progres cicilan, tagihan berikutnya | **Bayar Sekarang**, tombol ajukan nonaktif dengan penjelasan "Lunasi pinjaman berjalan untuk mengajukan lagi" |
| Menunggak | Kartu berwarna merah, jumlah hari terlambat | **Bayar Sekarang**, ditonjolkan |

| Aspek | Detail |
|---|---|
| Perilaku | Tarik ke bawah untuk memuat ulang. Nominal bisa disembunyikan dengan ikon mata. Data terakhir ditampilkan lebih dulu, lalu diperbarui di belakang layar |

Kondisi tombol pengajuan mengikuti field `boleh_ajukan` dari `GET /dashboard`, bukan disimpulkan sendiri oleh aplikasi.

---

## S-08 & S-09 Pengajuan

| Aspek | Detail |
|---|---|
| Elemen S-08 | Slider nominal Rp 1 juta sampai Rp 12 juta, pilihan tenor 3, 6, atau 12 bulan, ringkasan cicilan per bulan dan total pengembalian |
| Validasi | Batas slider dipasang keras, sehingga nasabah tidak bisa melewati Rp 12 juta atau tenor 12 bulan |
| Perilaku | Perhitungan tampil langsung saat slider digeser, lalu dipastikan ulang ke server sebelum lanjut |
| Elemen S-09 | Rincian final, dokumen perjanjian, centang persetujuan yang baru aktif setelah dokumen dibaca sampai bawah, tanda tangan digital |
| Kondisi tidak ideal | Tombol ajukan langsung dikunci setelah ditekan, dan permintaan diberi penanda unik supaya tap ganda tidak membuat dua pengajuan |

> Cara menampilkan dokumen perjanjian belum diputuskan: PDF viewer di dalam aplikasi, atau halaman web. Bergantung pada penyedia tanda tangan digital yang dipilih.

---

## S-10 Status Pengajuan

| Aspek | Detail |
|---|---|
| Perilaku | Penanda tiga tahap dengan keterangan "biasanya selesai dalam 2 menit". Status diperiksa tiap 5 detik pada dua menit pertama, lalu melambat |
| Kondisi tidak ideal | Nasabah boleh menutup aplikasi. Hasil tetap dikirim lewat email dan SMS, jadi layar ini bukan syarat. Bila lewat 15 menit, tampilkan pesan bahwa pengajuan sedang diperiksa tim |
| Bila diterima | Nominal disetujui (bisa lebih kecil dari yang diminta, sertakan penjelasan), tenor, cicilan, hitung mundur masa berlaku penawaran, dan tombol setuju |
| Bila ditolak | Alasan dengan bahasa yang mudah dipahami, bukan kode teknis, ditambah informasi kapan boleh mengajukan lagi |

> Seberapa detail alasan penolakan boleh ditampilkan perlu dicek ke tim risk dan compliance. Terlalu detail bisa dimanfaatkan untuk mengakali sistem penilaian.

---

## S-12 Detail Pinjaman & Cicilan

| Aspek | Detail |
|---|---|
| Elemen | Sisa hutang di bagian atas, ringkasan kontrak, tautan unduh perjanjian, daftar cicilan dengan penanda status berwarna, tombol bayar pada cicilan berjalan |
| Perilaku | Cicilan yang sedang berjalan otomatis terlihat saat layar dibuka |
| Kondisi tidak ideal | Bila pinjaman sudah lunas, tampilkan penanda lunas dan tombol ajukan pinjaman baru muncul kembali |

---

## S-13 Pembayaran

| Aspek | Detail |
|---|---|
| Elemen | Nominal tagihan, pilihan bank, nomor virtual account dengan tombol salin, hitung mundur masa berlaku, langkah pembayaran per bank |
| Perilaku | Status diperiksa berkala selama layar terbuka. Bila pembayaran masuk, tampilkan animasi berhasil lalu kembali ke detail pinjaman dengan data terbaru |
| Kondisi tidak ideal | Virtual account kedaluwarsa, tombol berubah menjadi buat nomor baru. Bila nasabah membayar kurang dari tagihan, catat sebagai pembayaran sebagian dan tampilkan sisanya dengan jelas |

> Apakah nasabah boleh membayar lebih besar dari tagihan (untuk pelunasan dipercepat) masih menunggu keputusan produk. Kalau diizinkan, layar ini perlu tambahan opsi pelunasan.

---

## S-14 & S-15 Notifikasi dan Profil

| Aspek | Detail |
|---|---|
| S-14 | Daftar notifikasi dengan pembeda sudah dibaca atau belum. Diketuk akan membuka layar terkait |
| S-15 | Data profil hanya bisa dibaca, perubahan data penting lewat layanan pelanggan. Ada tombol aktifkan login biometrik, ubah password, dan keluar |
| Kondisi tidak ideal | Tombol biometrik disembunyikan bila perangkat tidak punya sensor, disertai penjelasan singkat |

---

## Aturan Berlaku di Semua Layar

| Topik | Ketentuan |
|---|---|
| Sesi | Diam 5 menit, layar terkunci dan minta biometrik atau PIN |
| Keamanan tampilan | Screenshot dinonaktifkan di layar KTP, perjanjian, dan virtual account |
| Gagal jaringan | Coba ulang otomatis maksimal 3 kali, lalu tampilkan tombol coba lagi |
| Bahasa dan format | Bahasa Indonesia, format rupiah `Rp 8.000.000`, tanggal `05 Agu 2026` |
| Aksesibilitas | Ukuran tombol nyaman disentuh, kontras warna cukup, mendukung pembesaran teks |

## Belum Dirancang

- **Layar Lupa Password.** Alurnya bergantung pada keputusan apakah reset password wajib disertai verifikasi ulang identitas.
- **Onboarding pertama kali.** Slider pengenalan fitur sebelum layar login, sifatnya opsional dan belum saya rancang.
- **Riwayat transaksi terpisah.** Sekarang riwayat cicilan dan pembayaran menyatu di S-12. Kalau ke depan ada beberapa pinjaman yang sudah lunas, kemungkinan perlu layar riwayat sendiri.
- **Perilaku saat aplikasi versi lama.** Perlu mekanisme paksa perbarui aplikasi, tapi aturan versi minimum belum ditetapkan.
