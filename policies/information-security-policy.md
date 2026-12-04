# Kebijakan Keamanan Informasi

| Kode | Versi | Pemilik | Disetujui | Tinjau ulang |
|---|---|---|---|---|
| POL-SEC-01 | 1.0 | IT Manager | Direktur | Setiap 12 bulan |

**Rujukan:** ISO/IEC 27001:2022 (Annex A), UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.

## 1. Tujuan
Melindungi kerahasiaan, integritas, dan ketersediaan informasi perusahaan dan data pribadi pelanggan.

## 2. Ruang lingkup
Seluruh karyawan, kontraktor, dan pihak ketiga yang mengakses sistem perusahaan, termasuk perangkat pribadi (BYOD) yang dipakai untuk bekerja.

## 3. Klasifikasi informasi
| Kelas | Contoh | Perlakuan |
|---|---|---|
| Rahasia | Data pribadi pelanggan, gaji, kredensial, kontrak | Akses berdasar kebutuhan, terenkripsi saat disimpan dan dikirim, tidak boleh di drive pribadi |
| Internal | SOP, laporan internal | Hanya untuk karyawan |
| Publik | Materi pemasaran, website | Bebas dibagikan setelah disetujui |

## 4. Kontrol akses
- Satu akun per orang; akun bersama dilarang kecuali akun layanan yang tercatat.
- **MFA wajib** untuk email, VPN, panel admin, dan aplikasi cloud.
- Prinsip *least privilege*; hak admin hanya lewat permintaan tiket dan disetujui atasan.
- Review hak akses setiap 3 bulan oleh pemilik sistem.
- Akun karyawan keluar dinonaktifkan **di hari terakhir kerja** (lihat checklist offboarding).

## 5. Kata sandi
Minimal 12 karakter, tidak dipakai ulang di layanan lain, disimpan di password manager perusahaan. Tidak ada kewajiban ganti berkala kecuali ada indikasi bocor (sesuai NIST SP 800-63B).

## 6. Perangkat
Enkripsi disk aktif, antivirus/EDR aktif, update OS maksimal 14 hari setelah rilis (patch kritis 72 jam), layar terkunci otomatis 5 menit.

## 7. Backup
Pola 3-2-1 (3 salinan, 2 media, 1 di luar lokasi). Uji restore minimal sekali per bulan dan hasilnya dicatat.

## 8. Insiden keamanan
Setiap dugaan insiden (phishing, perangkat hilang, akun dibobol) **wajib** dilaporkan ke helpdesk dalam 1 jam. Kebocoran data pribadi diberitahukan kepada subjek data dan lembaga terkait paling lambat **3×24 jam** sesuai UU PDP Pasal 46.

## 9. Sanksi
Pelanggaran ditangani sesuai peraturan perusahaan.
