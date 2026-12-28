# Evaluasi Keamanan Cloud – Kelompok 5
## Modul P12 – 2026

Alat yang digunakan:
- Trivy 0.76.0
- Composer 2.10.3
- Semgrep 1.182.1
- GitHub Security Log

## 1. Ringkasan

Evaluasi keamanan dilakukan terhadap konfigurasi aplikasi, container image, dependency, secret dalam repository, dan konfigurasi Infrastructure as Code (IaC).

Pemeriksaan menggunakan Trivy, Composer Audit, Semgrep, dan GitHub Security Log. Hasil menunjukkan adanya vulnerability pada container image, temuan static analysis, serta kredensial latihan yang terdeteksi oleh aturan custom secret scan.

Temuan digunakan sebagai dasar penentuan risiko, mitigasi, dan prioritas perbaikan untuk Modul P13. Beberapa hasil berasal dari konfigurasi simulasi sehingga tidak dapat dianggap sebagai kondisi infrastruktur cloud produksi.

Modul F melengkapi proses keamanan melalui konfigurasi CI GitHub Actions yang mencakup Composer Audit, Docker Build, Health Check, dan Trivy Image Scan. Pemindaian Trivy pada pipeline dikonfigurasi untuk menghentikan job apabila ditemukan vulnerability CRITICAL, dengan opsi ignore-unfixed untuk temuan yang belum memiliki perbaikan.

Dependabot juga dikonfigurasi untuk memeriksa pembaruan dependency Composer, Docker, dan GitHub Actions setiap minggu, dengan cooldown 7 hari. Konfigurasi tersebut mendukung pemeliharaan keamanan berkelanjutan, tetapi status keberhasilan pipeline dan aktivitas pembaruan Dependabot harus dibuktikan melalui hasil run dan riwayat repository.

## 2. Temuan Gabungan (Tabel 7)

| ID | Gejala | Bukti | Penyebab dan Dampak | Tingkat |
|---|---|---|---|---|
| T-01 | Header Apache/PHP menampilkan versi server | A.3 – curl -sI | Konfigurasi bawaan mengungkap informasi versi yang dapat membantu fingerprinting | Rendah |
| T-02 | Container image memiliki vulnerability paket | B.2 – Trivy image | Paket OS dan dependency dapat memiliki CVE yang berisiko jika komponen terdampak digunakan | CRITICAL–LOW berdasarkan hasil scan |
| T-03 | Kredensial latihan terdeteksi pada konfigurasi | D.3 – Trivy custom secret scan, 4 HIGH | Kredensial latihan tersimpan dalam file dan berisiko jika digunakan atau dipublikasikan pada produksi | Risiko diterima sementara untuk lab |
| T-04 | Temuan static analysis pada source code | C.4 – Semgrep, 5 blocking findings | Pola kode yang perlu ditinjau dapat menimbulkan risiko keamanan atau kualitas | Perlu triase per temuan |
| T-05 | Temuan Terraform dari konfigurasi simulasi | D.1 – Trivy config | Konfigurasi simulasi bucket dan database memiliki pengaturan yang berisiko | Simulasi, bukan infrastruktur aktual |
| T-06 | Pemeriksaan keamanan otomatis dan pembaruan dependency telah dikonfigurasi | F – GitHub Actions CI dan Dependabot | CI menjalankan Composer Audit, build image, health check, dan Trivy scan. Dependabot memeriksa pembaruan dependency secara berkala | Perlu bukti run pipeline dan aktivitas Dependabot |


Catatan:
- Trivy D.3 menemukan 4 HIGH: 3 pola password/connection string latihan dan 1 false positive berupa URL contoh pada komentar index.php.
- Hasil Terraform D.1 berasal dari konfigurasi simulasi, bukan aset Terraform asli kelompok.
- Hasil Trivy image menunjukkan 2.079 vulnerability pada image yang diperiksa.
- Severity Semgrep dan secret scan tidak dijumlahkan ke tabel vulnerability image karena berasal dari alat dan kategori temuan yang berbeda.

## 3. Temuan per Tingkat (Tabel 8)

| Sumber pemeriksaan | CRITICAL | HIGH | MEDIUM | LOW | Temuan / Keterangan |
|---|---:|---:|---:|---:|---|
| Trivy image B.2 | 5 | 202 | 758 | 1.080 | 34 UNKNOWN; total 2.079 temuan |
| Trivy config D.1 simulasi | 0 | 7 | 4 | 2 | Total 13 temuan |
| Secret D.2–D.3 custom rules | 0 | 4 | 0 | 0 | 4 temuan HIGH, termasuk pola kredensial latihan dan false positive |
| Composer Audit C | 0 | 0 | 0 | 0 | Tidak ditemukan security advisory |
| PHPStan C | 0 | 0 | 0 | 0 | 0 error pada pemeriksaan sebelumnya; belum dijalankan ulang |
| Semgrep C.4 | N/A | N/A | N/A | N/A | 5 temuan: 3 WARNING dan 2 INFO |
| Checklist A | N/A | N/A | N/A | N/A | 4 lulus, 7 gagal, 9 belum diperiksa |

Catatan:
- Hasil Trivy image menggunakan image `tb-app:24161562042-pinned`.
- Total 2.079 merupakan gabungan CRITICAL, HIGH, MEDIUM, LOW, dan UNKNOWN.
- Hasil Terraform berasal dari konfigurasi simulasi, bukan infrastruktur produksi.
- Secret scan menggunakan custom rules; temuan tidak otomatis berarti seluruh pola merupakan kredensial aktif.
- Composer Audit tidak menemukan advisory.
- Hasil PHPStan berasal dari pemeriksaan sebelumnya dan belum diverifikasi ulang.
- Semgrep menghasilkan 3 WARNING dan 2 INFO. Severity Semgrep tidak disamakan dengan severity Trivy.
- Checklist merupakan penilaian kepatuhan, bukan hasil vulnerability scan.

## 4. Skor Kepatuhan (G.3)

Jumlah checklist Modul P12: 20 butir.

Skor sementara dihitung dari butir yang telah dinyatakan lulus:

Skor sementara = 4 / 20 × 100% = 20%

Target minimal 90%, yaitu 18 dari 20 butir lulus.

| Keterangan | Hasil |
|---|---|
| Jumlah checklist | 20 |
| Target minimal | 18 butir (90%) |
| Jumlah lulus | 4 |
| Jumlah gagal | 7 |
| Belum diperiksa | 9 |
| Skor sementara | 20% |
| Status | Belum memenuhi target; verifikasi 9 butir tersisa diperlukan |

Catatan: Skor 20% merupakan skor sementara berdasarkan 4 butir yang sudah terkonfirmasi lulus, bukan nilai final setelah seluruh checklist diverifikasi.

## 5. Target vs Hasil Keamanan (Tabel 9)

| Indikator | Target | Hasil Pemeriksaan | Status |
|---|---|---|---|
| Vulnerability CRITICAL pada image | 0 | 5 | Belum memenuhi |
| Vulnerability HIGH pada image | Ditriase dan dimitigasi | 202 | Perlu triase |
| Vulnerability MEDIUM pada image | Ditriase sesuai risiko | 758 | Perlu triase |
| Vulnerability LOW pada image | Dicatat dan dipantau | 1.080 | Perlu evaluasi |
| Total vulnerability image | Diminimalkan | 2.079, termasuk 34 UNKNOWN | Perlu perbaikan |
| Secret nyata dalam repository | 0 | 4 temuan custom rule; perlu validasi apakah secret aktif | Perlu validasi |
| Composer dependency advisory | 0 | Tidak ditemukan advisory pada audit sebelumnya | Memenuhi berdasarkan hasil audit sebelumnya |
| Semgrep blocking finding | 0 sebelum deployment | 5 temuan: 3 WARNING dan 2 INFO | Perlu review dan triase |
| Checklist keamanan | Minimal 18 dari 20 (90%) | 4 lulus, 7 gagal, 9 belum diperiksa | Belum memenuhi target sementara |
| Port database terbuka ke publik | 0 | Belum diverifikasi | Belum dinilai |
| MFA anggota repository | 100% | Belum diverifikasi | Belum dinilai |

Catatan:
- Hasil Trivy image menggunakan image `tb-app:24161562042-pinned`.
- Total 2.079 terdiri dari 5 CRITICAL, 202 HIGH, 758 MEDIUM, 1.080 LOW, dan 34 UNKNOWN.
- Angka hasil scan tidak otomatis berarti seluruh temuan exploitable pada aplikasi. Temuan perlu ditriase berdasarkan paket, exploitability, ketersediaan perbaikan, dan relevansi runtime.
- Secret scan menggunakan custom rules. Empat temuan mencakup pola kredensial latihan dan satu false positive; status kredensial aktif perlu divalidasi.
- Semgrep menghasilkan 3 WARNING dan 2 INFO. Hasilnya perlu ditinjau satu per satu sebelum menyatakan semua temuan sebagai blocking.
- Skor checklist sementara 20%, berdasarkan 4 butir lulus dari 20 butir; 9 butir belum diperiksa.
- Status paparan port database dan MFA perlu dikonfirmasi dengan bukti pemeriksaan aktual sebelum laporan final.

## 6. Risiko yang Diterima

| Temuan | Keputusan | Alternatif yang Ditolak | Dampak | Peninjauan |
|---|---|---|---|---|
| Password latihan di docker-compose.yml | Diterima sementara untuk lab | Menghapus semua konfigurasi latihan saat ini | Tidak boleh digunakan untuk produksi; perlu secret management | Sebelum deployment |
| Connection string latihan di docker-compose.yml | Diterima sementara untuk lab | Menyimpan kredensial produksi langsung dalam repository | Kredensial latihan berisiko bila disalahgunakan | Sebelum deployment |
| Connection string latihan di k8s/app.yaml | Diterima sementara untuk latihan Kubernetes | Menggunakan kredensial produksi pada manifest | Tidak boleh digunakan pada deployment nyata | Sebelum deployment |
| URL contoh pada index.php | False positive | Menghapus komentar contoh yang tidak berisi secret nyata | Tidak ada kredensial aktif yang terdeteksi pada baris ini | Saat aturan Trivy diperbarui |

Mitigasi:
- Tidak menggunakan password latihan pada lingkungan produksi.
- Menggunakan environment variable atau secret manager untuk kredensial.
- Melakukan rotasi jika kredensial latihan pernah dipakai pada layanan nyata.
- Memindai repository dan image secara berkala.
- Memeriksa kembali temuan secret sebelum deployment.
- Menghindari penyimpanan kredensial produksi di repository.

## 7. Prioritas Perbaikan untuk P13 (Tabel 10–11)

### Matriks Prioritas Perbaikan

| Prioritas | Temuan | Dampak | Effort | Rencana Perbaikan |
|---|---|---|---|---|
| P1 - Sangat Tinggi | 5 vulnerability CRITICAL pada image | Potensi risiko keamanan image | Sedang–Tinggi | Identifikasi paket terdampak, cek versi perbaikan, update dependency/base image, rebuild dan scan ulang |
| P1 - Sangat Tinggi | 5 temuan static analysis Semgrep | Potensi kelemahan kode atau konfigurasi | Sedang | Review satu per satu, perbaiki temuan valid, dokumentasikan false positive, jalankan scan ulang |
| P1 - Sangat Tinggi | Kredensial latihan terdeteksi aturan custom Trivy | Risiko kredensial disalahgunakan bila aktif atau terpapar | Rendah–Sedang | Ganti dengan environment variable atau secret manager sebelum deployment; rotasi jika merupakan kredensial nyata |
| P2 - Tinggi | 202 vulnerability HIGH pada image | Risiko keamanan komponen | Sedang | Triase berdasarkan paket, exploitability, dan fix tersedia; update komponen yang relevan |
| P2 - Tinggi | 758 vulnerability MEDIUM pada image | Risiko menengah pada komponen | Sedang | Evaluasi relevansi runtime dan jadwalkan perbaikan sesuai risiko |
| P3 - Menengah | 1.080 vulnerability LOW pada image | Risiko lebih rendah namun tetap perlu pemantauan | Sedang–Tinggi | Catat, pantau, dan perbaiki saat pembaruan komponen berikutnya |
| P2 - Tinggi | Checklist, paparan database, dan MFA belum diverifikasi | Belum ada bukti pemenuhan kontrol | Rendah | Lakukan pemeriksaan dan dokumentasikan hasil aktual |
| P3 - Menengah | Temuan Terraform dari konfigurasi simulasi | Hasil belum merepresentasikan infrastruktur cloud nyata | Rendah | Validasi terhadap konfigurasi asli sebelum dijadikan keputusan deployment |

### Rencana Tindak Lanjut P13

| Tugas | Penanggung Jawab (Peran) | Bukti Penyelesaian |
|---|---|---|
| Triase dan perbaikan vulnerability image | Anggota yang menangani Docker/image security | Hasil Trivy setelah perbaikan dan daftar vulnerability tersisa |
| Review 5 temuan static analysis Semgrep | Anggota yang menangani code security | Log scan ulang dan dokumentasi keputusan tiap temuan |
| Mengamankan kredensial latihan | Anggota yang menangani secret/configuration security | Konfigurasi tanpa kredensial sensitif dan hasil secret scan |
| Verifikasi checklist, MFA, dan akses database | Anggota yang menangani audit/control security | Checklist dengan bukti dan screenshot pengaturan |
| Validasi temuan Terraform simulasi | Anggota yang menangani cloud/IaC security | Hasil pemeriksaan konfigurasi aktual atau catatan batas simulasi |

Catatan:
- Penanggung jawab ditulis berdasarkan peran, bukan nama anggota. Kelompok perlu menetapkan nama sesuai pembagian tugas P13.
- Prioritas dapat berubah setelah triase dan validasi exploitability.
- Temuan CRITICAL dan HIGH perlu ditinjau sebelum deployment ke lingkungan nyata.

## 8. Jawaban Analisis G.7

### 1. Mengapa .dockerignore dan aturan bawaan Trivy bisa memberi rasa aman yang keliru? Apa bedanya daftar larangan dan daftar izin?

.dockerignore membatasi file yang dimasukkan ke build context, tetapi tidak otomatis menghapus secret dari Git repository atau image yang sudah dibuat. Aturan bawaan Trivy mendeteksi pola secret yang dikenal, tetapi tidak menjamin semua jenis secret terdeteksi.

Daftar larangan memblokir pola yang diketahui berbahaya, sedangkan daftar izin hanya menerima pola yang secara eksplisit dinyatakan aman. Keduanya perlu dipadukan dengan review manual dan pengelolaan secret yang benar.

### 2. Mengapa pipeline memakai ignore-unfixed: true? Apa risikonya bila CRITICAL tanpa perbaikan dibiarkan, dan bagaimana kelompok memantaunya?

ignore-unfixed digunakan agar scan dapat memprioritaskan kerentanan yang sudah tersedia perbaikannya. Namun, kerentanan CRITICAL tanpa patch tetap memiliki risiko dan tidak boleh dianggap aman.

Kelompok perlu mencatat CVE, memantau rilis patch, memperbarui base image, menjalankan scan berkala, dan membatasi eksposur layanan sampai risiko dapat dikurangi.

### 3. Digest membuat base image tidak berubah; Dependabot mengusulkan perubahan. Mengapa keduanya perlu dipasang bersama?

Digest memastikan build menggunakan image yang sama dan dapat direproduksi. Namun, digest yang terkunci dapat menjadi usang dan tetap membawa kerentanan.

Dependabot mengusulkan pembaruan digest atau dependency agar perubahan dapat ditinjau dan diuji melalui CI. Keduanya diperlukan untuk menjaga konsistensi sekaligus pembaruan keamanan.

### 4. Anggota yang hanya memeriksa konfigurasi Render/Neon sebaiknya diberi peran apa? Mengapa ReadOnlyAccess AWS tetap bisa membaca isi bucket?

Anggota yang hanya melakukan pemeriksaan sebaiknya menggunakan peran Viewer atau Reader sesuai provider dan kebutuhan tugas, dengan hak akses minimum.

ReadOnlyAccess AWS dapat mencakup izin membaca objek dan isi bucket, bukan hanya melihat konfigurasi. Karena itu, hak akses harus diperiksa berdasarkan kebijakan yang benar-benar diberikan, bukan hanya nama perannya.
EOF

## 9. Validasi Keamanan dan Health Check CI Terbaru

Pengujian CI terbaru menggunakan image dengan tag commit `96ff1f7`.

| No | Pengujian | Hasil | Status |
|---|---|---|---|
| 1 | Docker Build | Image berhasil dibangun menggunakan PHP 8.4 Apache dengan base image digest yang dipin | LULUS |
| 2 | Composer Audit | No security vulnerability advisories found | LULUS |
| 3 | Trivy Vulnerability Scan | 0 vulnerabilities terdeteksi pada hasil scan | LULUS |
| 4 | Trivy Secret Scan | 0 secrets terdeteksi pada target scan | LULUS |
| 5 | Docker Compose | Container aplikasi dan database berhasil berjalan | LULUS |
| 6 | Database Health Check | PostgreSQL berstatus Healthy | LULUS |
| 7 | Application Health Check | Aplikasi berstatus Healthy | LULUS |
| 8 | HTTP Health Endpoint | Endpoint `/health` mengembalikan `{"status":"ok","db":"ok"}` | LULUS |

Catatan:
- Hasil ini berasal dari log CI terbaru dan tidak menggantikan hasil scan historis pada image sebelumnya.
- Hasil Trivy merupakan hasil scan pada image dan konfigurasi pemindaian yang digunakan dalam workflow CI.
- Hasil health check membuktikan aplikasi dapat berjalan dan terhubung ke database pada lingkungan pengujian CI.
- Skor checklist G.3 tetap menunggu verifikasi checklist secara terpisah.

## 10. Pembaruan Pemeriksaan Terraform Bucket P6

Pemeriksaan ulang dilakukan terhadap konfigurasi Terraform bucket
`bucket-p4-cloud-security-lab` setelah perbaikan konfigurasi keamanan.

| Tingkat | Sebelum perbaikan | Setelah perbaikan |
|---|---:|---:|
| CRITICAL | 0 | 0 |
| HIGH | 5 | 0 |
| MEDIUM | 1 | 0 |
| LOW | 1 | 1 |
| UNKNOWN | 0 | 0 |
| **Total** | **7** | **1** |

Perbaikan yang dilakukan:
- Mengaktifkan seluruh pengaturan S3 Public Access Block.
- Menambahkan AWS KMS untuk enkripsi bucket.
- Mengaktifkan rotasi kunci KMS.
- Mengaktifkan S3 Versioning.

Temuan tersisa:
- AWS-0089 (LOW): S3 bucket belum mengaktifkan access logging.

Catatan:
- Hasil ini khusus untuk konfigurasi Terraform bucket P6 dan tidak menggantikan hasil pemeriksaan Terraform simulasi sebelumnya pada D.1.
- Hasil Trivy menunjukkan 0 CRITICAL, 0 HIGH, 0 MEDIUM, dan 1 LOW.
- Konfigurasi masih berupa perubahan file lokal dan belum diterapkan ke AWS.
- Laporan JSON hasil pemindaian akhir disimpan sebagai
  `trivy-config-report-final.json`.

