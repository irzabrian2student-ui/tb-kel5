# Evaluasi Keamanan - Kelompok 5
Tanggal: 28 Desember 2026 (P12)

Alat:
- Trivy 0.76.0
- Composer 2.10.3
- PHPStan 2.3.1
- Semgrep 1.182.1

## G.4 Target vs Hasil Keamanan

| Metrik | Target | Hasil | Status |
|---|---|---|---|
| CVE CRITICAL di image | 0 | 5 | Belum tercapai |
| CVE HIGH di image | Ada rencana perbaikan | 202 | Perlu perbaikan |
| Kepatuhan konfigurasi | >= 90% | Belum diperiksa | Belum diketahui |
| Port DB terbuka ke internet | 0 | Belum diperiksa | Belum diketahui |
| Akun dengan MFA | 100% | Belum diperiksa | Belum diketahui |
| Secret di repo | 0 | Belum diperiksa | Belum diketahui |
| Dependensi rentan | 0 | 0 (Composer) | Tercapai |
| Waktu perbaikan | CRITICAL <= 3 hari, HIGH <= 14 hari | Belum ada data | Belum diketahui |

Catatan:
Pemindaian Trivy pada image
ghcr.io/irzabrian2student-ui/tb-kel5:dev
menghasilkan 207 kerentanan, terdiri dari 5 CRITICAL
dan 202 HIGH. Pemindaian Composer mendeteksi 0 kerentanan.

## G.5 Prioritas dan Daftar untuk P13

| No | Temuan | Prioritas | Jenis optimasi | Rencana perbaikan |
|---|---|---|---|---|
| 1 | 5 CVE CRITICAL | Kerjakan dulu | Hardening | Identifikasi paket terdampak dan perbarui |
| 2 | 202 CVE HIGH | Rencanakan | Hardening | Periksa ketersediaan perbaikan dan perbarui |

Catatan:
Prioritas akhir ditentukan setelah detail setiap CVE diperiksa.
Daftar tugas anggota P13 dilengkapi berdasarkan pembagian tugas kelompok.

## G.6 Dokumentasi Keamanan

### 1. Ringkasan
Pemindaian keamanan dilakukan pada image aplikasi kelompok menggunakan Trivy.
Ditemukan 5 kerentanan CRITICAL dan 202 kerentanan HIGH.
Pemindaian Composer tidak menemukan kerentanan.

### 2. Temuan
- CRITICAL: 5 temuan.
- HIGH: 202 temuan.
- Composer: 0 temuan.

### 3. Temuan per Tingkat
Total temuan Trivy adalah 207 kerentanan:
5 CRITICAL dan 202 HIGH.

### 4. Skor Kepatuhan
Belum dihitung. Menunggu pemeriksaan 20 butir checklist.

### 5. Target vs Hasil
Mengacu pada tabel G.4.

### 6. Risiko yang Diterima
Belum ada risiko yang ditetapkan untuk diterima.
Keputusan akan dibuat setelah temuan diperiksa.

### 7. Prioritas untuk P13
- Memeriksa dan memperbaiki kerentanan CRITICAL.
- Menyusun rencana perbaikan kerentanan HIGH.
- Melakukan pemindaian ulang setelah perbaikan.
