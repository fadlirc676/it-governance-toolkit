# Scorecard KPI Departemen TI

Dilaporkan bulanan ke manajemen. Sumber data: OpsDesk (tiket & aset), Grafana (uptime), log change.

| Area | KPI | Rumus | Target |
|---|---|---|---|
| Layanan | Kepatuhan SLA tiket | tiket selesai dalam SLA ÷ total tiket selesai | ≥ 95% |
| Layanan | MTTR insiden P1/P2 | rata-rata (waktu pulih − waktu lapor) | ≤ 4 jam |
| Layanan | First Contact Resolution | tiket selesai di kontak pertama ÷ total | ≥ 70% |
| Layanan | CSAT | rata-rata survei 1–5 setelah tiket ditutup | ≥ 4,3 |
| Infrastruktur | Uptime layanan Tier 1 | waktu tersedia ÷ total waktu | ≥ 99,5% |
| Infrastruktur | Uji restore berhasil | uji berhasil ÷ uji dilakukan | 100% |
| Keamanan | Patch compliance | perangkat ter-update ≤ 14 hari ÷ total | ≥ 95% |
| Keamanan | Cakupan MFA | akun dengan MFA ÷ total akun | 100% |
| Keamanan | Klik simulasi phishing | yang mengklik ÷ penerima | ≤ 5% |
| Perubahan | Change success rate | perubahan tanpa insiden ÷ total | ≥ 95% |
| Biaya | Realisasi anggaran TI | realisasi ÷ anggaran | 90–100% |
| Aset | Akurasi inventaris | aset terverifikasi saat audit ÷ tercatat | ≥ 98% |

## Template laporan bulanan
1. **Ringkasan eksekutif** (3 kalimat: apa yang baik, apa yang buruk, keputusan yang dibutuhkan)
2. Tabel KPI: bulan ini vs bulan lalu vs target, dengan indikator ▲▼
3. Insiden signifikan dan akar masalahnya
4. Status proyek TI
5. Risiko teratas (dari risk register)
6. Permintaan keputusan / anggaran
