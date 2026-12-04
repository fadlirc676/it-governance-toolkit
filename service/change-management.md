# Prosedur Change Management

**Rujukan:** ITIL 4 Change Enablement.

## Jenis perubahan
| Jenis | Contoh | Persetujuan | Lead time |
|---|---|---|---|
| Standard | Reset password, tambah user, install software dari katalog | Pra-disetujui | – |
| Normal | Upgrade server, ubah firewall, deploy aplikasi | IT Manager (CAB untuk dampak tinggi) | 3 hari kerja |
| Emergency | Patch zero-day, pemulihan insiden P1 | IT Manager (boleh lisan, dicatat setelahnya) | Segera |

## Formulir Request for Change (RFC)
| Field | Isi |
|---|---|
| No. RFC / tiket | |
| Pemohon | |
| Deskripsi perubahan | |
| Alasan bisnis | |
| Sistem terdampak | |
| Analisis risiko (Rendah/Sedang/Tinggi) | |
| Rencana implementasi (langkah) | |
| **Rencana rollback** | wajib diisi |
| Jendela waktu | (di luar jam kerja untuk perubahan berdampak) |
| Uji setelah perubahan | |
| Persetujuan | |

## Aturan
1. Tidak ada perubahan produksi pada hari Jumat sore atau menjelang libur panjang, kecuali emergency.
2. Perubahan tanpa rencana rollback tidak disetujui.
3. Setiap perubahan yang menyebabkan insiden ditinjau dalam post-incident review.
4. Metrik: **change success rate** dan jumlah *emergency change* per bulan.
