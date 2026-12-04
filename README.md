# IT Governance Toolkit

![COBIT](https://img.shields.io/badge/COBIT-2019-0a66c2) ![ITIL](https://img.shields.io/badge/ITIL-4-6f42c1) ![ISO](https://img.shields.io/badge/ISO%2FIEC-27001%3A2022-2ea44f) ![UU PDP](https://img.shields.io/badge/UU%20PDP-27%2F2022-red)

Kumpulan **kebijakan, prosedur, dan template manajemen TI** untuk perusahaan kecil–menengah di Indonesia. Bisa langsung diadaptasi tanpa harus menyusun dari nol.

Ini sisi pekerjaan IT Manager yang jarang terlihat di GitHub: memastikan TI **terkelola, terukur, dan patuh**, bukan hanya sekadar berjalan.

## Isi

| Area | Dokumen | Kerangka acuan |
|---|---|---|
| Kebijakan | [Keamanan Informasi](policies/information-security-policy.md) · [Acceptable Use](policies/acceptable-use-policy.md) | ISO/IEC 27001:2022, UU PDP, NIST 800-63B |
| Kontinuitas | [BCP & DRP](continuity/bcp-drp.md): BIA, RTO/RPO, skenario ransomware | ISO 22301, ITIL 4 |
| Risiko | [Risk register](risk/it-risk-register.csv) + [metodologi](risk/README.md) | COBIT 2019 APO12 |
| Layanan | [Change management](service/change-management.md) · [KPI scorecard](service/it-kpi-scorecard.md) · [RACI](service/raci-matrix.md) | ITIL 4, COBIT 2019 |
| SDM & vendor | [Onboarding/offboarding](people/onboarding-offboarding-checklist.md) · [Evaluasi vendor](people/vendor-evaluation.md) | ISO/IEC 27001 A.5–A.6 |
| Strategi | [Roadmap TI 12 bulan](strategy/it-roadmap-template.md) | COBIT 2019 APO02 |

## Terhubung dengan repo lain

```
 it-governance-toolkit  ── kebijakan, SLA, KPI, risiko
        │
        ├── it-asset-helpdesk        → menjalankan SLA & inventaris, sumber data KPI
        ├── infra-monitoring-runbook → monitoring, runbook insiden, backup & offboarding script
        └── ddos-detection-lightgbm  → riset deteksi ancaman (mitigasi risiko R01/ketersediaan)
```

## Cara pakai

1. Fork / salin, ganti `[NAMA PERUSAHAAN]` dan pemilik dokumen.
2. Mulai dari **risk register**, karena prioritas lainnya mengikuti risiko teratas.
3. Sahkan kebijakan lewat direksi, lalu sosialisasikan dengan tanda tangan karyawan.
4. Ukur dengan **KPI scorecard** setiap bulan.

> Dokumen ini adalah template. Sesuaikan dengan konteks perusahaan dan konsultasikan aspek hukum dengan penasihat hukum.
