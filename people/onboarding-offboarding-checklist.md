# Checklist Onboarding & Offboarding TI

## Onboarding (dipicu tiket dari HR, H-3 sebelum hari pertama)
- [ ] Akun email & direktori dibuat dengan grup sesuai jabatan (bukan menyalin akun orang lain)
- [ ] MFA didaftarkan di hari pertama bersama helpdesk
- [ ] Laptop disiapkan: enkripsi disk, EDR, update OS, software standar jabatan
- [ ] Aset dicatat di OpsDesk atas nama karyawan + berita acara serah terima ditandatangani
- [ ] Akses aplikasi sesuai matriks hak akses jabatan, disetujui atasan
- [ ] Karyawan menandatangani Acceptable Use Policy
- [ ] Sesi singkat keamanan: phishing, password manager, cara lapor insiden

## Offboarding (dipicu tiket dari HR, **efektif hari terakhir kerja**)
- [ ] Akun direktori/email dinonaktifkan; sesi aktif dicabut
- [ ] Email diteruskan ke atasan selama 30 hari (bila diminta)
- [ ] Akses aplikasi SaaS, VPN, dan panel admin dicabut; SSH key dihapus (`user-offboarding.sh`)
- [ ] Kata sandi akun bersama yang pernah diketahui karyawan dirotasi
- [ ] Laptop & aset dikembalikan, dicocokkan dengan OpsDesk, data di-backup lalu di-wipe
- [ ] Lisensi dibebaskan untuk dipakai orang lain
- [ ] Data dipindahkan ke pemilik baru; akun dihapus permanen setelah masa retensi (90 hari)
- [ ] Tiket ditutup dengan bukti setiap langkah (jejak audit)
