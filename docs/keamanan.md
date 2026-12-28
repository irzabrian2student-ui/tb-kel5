
# Evaluasi Keamanan - Kelompok 5
Tanggal: 28 Desember 2026 (P12)

Alat:
- Trivy 0.76.0
- Composer 2.10.3
- PHPStan 2.3.1
- Semgrep 1.182.1

## 1. Ringkasan

Evaluasi keamanan dilakukan untuk mengidentifikasi kerentanan pada image aplikasi, konfigurasi, dependensi, dan repository. Pemindaian Trivy pada image ghcr.io/irzabrian2student-ui/tb-kel5:dev menemukan total 207 kerentanan, terdiri dari 5 CRITICAL dan 202 HIGH. Sementara itu, pemeriksaan Composer menunjukkan 0 kerentanan pada dependensi. Beberapa aspek keamanan lainnya masih memerlukan pemeriksaan lanjutan, terutama kepatuhan konfigurasi, akses database, MFA, secret repository, dan waktu perbaikan. Perbaikan akan diprioritaskan berdasarkan tingkat risiko dan dilanjutkan pada P13.

## 2. Temuan Keamanan (Tabel 7)

| No | Gejala / Temuan | Bukti | Penyebab | Dampak | Tingkat |
|---|---|---|---|---|---|
| 1 | Kerentanan kritis pada image | 5 CVE CRITICAL | Paket pada image memiliki kerentanan yang belum diperbaiki | Risiko eksploitasi sistem | CRITICAL |
| 2 | Kerentanan tinggi pada image | 202 CVE HIGH | Terdapat paket dengan versi rentan | Potensi gangguan keamanan aplikasi | HIGH |
| 3 | Kepatuhan konfigurasi belum diperiksa | Checklist 20 butir belum dievaluasi | Pemeriksaan konfigurasi belum selesai | Potensi konfigurasi tidak aman | Belum diketahui |
| 4 | Port database belum diperiksa | Belum ada hasil pemeriksaan | Pemeriksaan akses jaringan belum dilakukan | Risiko akses database tidak sah | Belum diketahui |
| 5 | MFA akun belum diperiksa | Belum ada bukti seluruh akun | Verifikasi MFA anggota belum selesai | Risiko pengambilalihan akun | Belum diketahui |
| 6 | Secret repository belum diperiksa | Belum ada hasil pemindaian | Pemeriksaan secret belum dilakukan | Potensi kebocoran kredensial | Belum diketahui |
| 7 | Dependensi aplikasi | Composer menemukan 0 kerentanan | Tidak ditemukan dependensi rentan pada pemeriksaan | Risiko dependensi lebih rendah | Tercapai |

## 3. Temuan per Tingkat (Tabel 8)

| Tingkat | Jumlah | Tindakan |
|---|---:|---|
| CRITICAL | 5 | Prioritas utama, identifikasi paket dan perbaiki |
| HIGH | 202 | Periksa ketersediaan patch dan susun rencana perbaikan |
| MEDIUM | Belum diperiksa | Menunggu hasil pemindaian lengkap |
| LOW | Belum diperiksa | Menunggu hasil pemindaian lengkap |

Total kerentanan Trivy yang teridentifikasi adalah 207, terdiri dari 5 CRITICAL dan 202 HIGH. Hasil Composer menunjukkan 0 kerentanan.

## 4. Skor Kepatuhan

- Total butir pemeriksaan: 20
- Butir memenuhi persyaratan: Belum diperiksa
- Butir gagal: Belum diperiksa
- Skor kepatuhan: Belum dihitung
- Target kepatuhan: minimal 90%

Kesimpulan: Pemeriksaan checklist keamanan belum selesai sehingga skor kepatuhan belum dapat ditentukan. Pemeriksaan akan dilanjutkan pada P13.

## 5. Target vs Hasil (Tabel 9)

| Metrik | Target | Hasil | Selisih | Status |
|---|---|---|---|---|
| CVE CRITICAL di image | 0 | 5 | +5 | Belum tercapai |
| CVE HIGH di image | Ada rencana perbaikan | 202 | Rencana perbaikan belum ditetapkan | Perlu perbaikan |
| Kepatuhan konfigurasi | ≥90% | Belum diperiksa | Belum dihitung | Belum diketahui |
| Port DB terbuka ke internet | 0 | Belum diperiksa | Belum dihitung | Belum diketahui |
| Akun dengan MFA | 100% | Belum diperiksa | Belum dihitung | Belum diketahui |
| Secret di repo | 0 | Belum diperiksa | Belum dihitung | Belum diketahui |
| Dependensi rentan | 0 | 0 (Composer) | 0 | Tercapai |
| Waktu perbaikan | CRITICAL ≤3 hari, HIGH ≤14 hari | Belum ada data | Belum dihitung | Belum diketahui |

## 6. Risiko yang Diterima

| Temuan | Keputusan | Alternatif yang Ditolak | Akibat | Ditinjau Ulang |
|---|---|---|---|---|
| 5 CVE CRITICAL | Belum diterima, wajib diperbaiki | Membiarkan kerentanan tanpa tindakan | Risiko eksploitasi tetap ada sampai perbaikan dilakukan | P13 |
| 202 CVE HIGH | Belum diterima, menunggu prioritas perbaikan | Mengabaikan seluruh temuan HIGH | Risiko keamanan tetap ada pada komponen terdampak | P13 |

Catatan:
Belum ada risiko keamanan yang secara resmi ditetapkan untuk diterima. Keputusan penerimaan risiko harus didasarkan pada bukti, alasan, alternatif yang ditolak, dampak, dan waktu peninjauan ulang. Tidak boleh menyimpan kredensial asli di repository.

## 7. Prioritas untuk P13 (Tabel 11)

| No | Prioritas | Tindakan | Target |
|---|---|---|---|
| 1 | Sangat tinggi | Identifikasi dan perbaiki 5 CVE CRITICAL | Maksimal 3 hari |
| 2 | Tinggi | Periksa 202 CVE HIGH dan ketersediaan pembaruan paket | Maksimal 14 hari |
| 3 | Tinggi | Melakukan pemeriksaan 20 butir checklist keamanan | P13 |
| 4 | Tinggi | Memeriksa port database agar tidak terbuka ke internet | P13 |
| 5 | Tinggi | Memastikan seluruh akun anggota menggunakan MFA | P13 |
| 6 | Sedang | Melakukan pemindaian secret pada repository | P13 |
| 7 | Sedang | Mempertahankan kondisi dependensi tanpa kerentanan melalui Composer audit | Berkala |

## 8. Kesimpulan

Berdasarkan hasil evaluasi P12, pemindaian image aplikasi menemukan 5 kerentanan CRITICAL dan 202 kerentanan HIGH. Pemeriksaan Composer menunjukkan tidak ditemukan kerentanan dependensi. Namun, beberapa pemeriksaan keamanan lainnya belum selesai sehingga belum dapat dinyatakan memenuhi target. Pada P13, kelompok akan memprioritaskan perbaikan kerentanan CRITICAL, menyusun rencana penanganan kerentanan HIGH, dan melengkapi pemeriksaan konfigurasi, akses database, MFA, serta secret repository.
