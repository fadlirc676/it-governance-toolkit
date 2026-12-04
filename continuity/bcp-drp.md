# Business Continuity & Disaster Recovery Plan

**Rujukan:** ISO 22301, ITIL 4 Service Continuity Management.

## 1. Analisis dampak bisnis (BIA)

| Layanan | Pemilik bisnis | Dampak bila mati | RTO | RPO | Tier |
|---|---|---|---|---|---|
| Email & kolaborasi | Semua divisi | Komunikasi pelanggan terhenti | 4 jam | 1 jam | 1 |
| Sistem keuangan / ERP | Finance | Tagihan dan pembayaran tertunda | 8 jam | 24 jam | 1 |
| Website & booking online | Marketing | Kehilangan pesanan baru | 4 jam | 24 jam | 1 |
| File server | Semua | Pekerjaan melambat | 24 jam | 24 jam | 2 |
| Printer & scanner | Admin | Gangguan kecil | 72 jam | – | 3 |

**RTO** = batas waktu layanan harus pulih. **RPO** = batas maksimal data yang boleh hilang.

## 2. Skenario dan strategi

| Skenario | Strategi pemulihan |
|---|---|
| Server utama rusak | Restore ke server cadangan/VM cloud dari backup harian |
| Ransomware | Isolasi jaringan → identifikasi cakupan → restore dari backup offline/immutable → reset seluruh kredensial |
| Internet kantor putus | Failover ke ISP kedua / modem 4G; layanan cloud tetap bisa diakses dari rumah |
| Kantor tidak bisa diakses | Kerja jarak jauh via VPN + laptop; daftar kontak darurat |
| Akun admin cloud dibobol | Pakai akun *break-glass* (disimpan offline) untuk mengambil alih, cabut sesi, audit log |

## 3. Tim dan kontak darurat
| Peran | Nama | Telepon | Cadangan |
|---|---|---|---|
| Incident Commander | IT Manager | | |
| Infrastruktur | | | |
| Komunikasi ke manajemen/pelanggan | | | |
| Vendor ISP / hosting / hardware | | | |

## 4. Prosedur aktivasi
1. Insiden P1 belum pulih dalam 50% RTO → IT Manager menyatakan **mode DR**.
2. Beri tahu manajemen dan pengguna lewat saluran cadangan (WhatsApp grup darurat).
3. Jalankan strategi pemulihan sesuai skenario, catat setiap langkah beserta jamnya.
4. Validasi layanan bersama pemilik bisnis sebelum dinyatakan pulih.
5. Post-incident review maksimal 5 hari kerja.

## 5. Pengujian
| Jenis uji | Frekuensi |
|---|---|
| Uji restore backup | Bulanan |
| Tabletop exercise (simulasi diskusi) | Per semester |
| Uji failover penuh | Tahunan |
