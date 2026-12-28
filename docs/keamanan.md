cat > docs/keamanan.md <<'EOF'
# Evaluasi Keamanan Cloud – Kelompok 5
## Modul P12 – 2026

Alat yang digunakan:
- Trivy 0.76.0
- Composer 2.10.3
- Semgrep 1.182.1
- GitHub Security Log

## 1. Ringkasan

Evaluasi keamanan dilakukan terhadap konfigurasi aplikasi, container image, dependency, dan secret dalam repository. Pemeriksaan menggunakan Trivy, Composer Audit, dan Semgrep. Hasil menunjukkan beberapa konfigurasi latihan perlu diperbaiki sebelum digunakan pada lingkungan produksi. Temuan telah dikelompokkan berdasarkan jenis risiko dan digunakan sebagai dasar penentuan prioritas perbaikan pada P13.

## 2. Temuan Gabungan (Tabel 7)

| ID | Gejala | Bukti | Penyebab dan Dampak | Tingkat |
|---|---|---|---|---|
| T-01 | Header Apache/PHP menampilkan versi server | A.3 – curl -sI | Konfigurasi bawaan mengungkap informasi versi yang dapat membantu fingerprinting | Rendah |
| T-02 | Image container memiliki potensi kerentanan paket | B.2 – Trivy image | Paket bawaan image dapat memiliki CVE; image perlu diperbarui dan dipindai berkala | Berdasarkan hasil scan |
| T-03 | Password latihan terdeteksi pada konfigurasi | D.3 – Trivy custom secret scan, 4 HIGH | Kredensial latihan tersimpan dalam file; berisiko jika digunakan atau dipublikasikan pada produksi | Sedang, risiko diterima sementara |
| T-04 | Temuan static analysis pada source code | C.4 – Semgrep, 5 blocking findings | Pola kode yang perlu ditinjau dapat menimbulkan risiko keamanan atau kualitas | Perlu triase per temuan |
| T-05 | Temuan Terraform dari konfigurasi simulasi | D.1 – Trivy config | Konfigurasi simulasi bucket dan database memiliki pengaturan yang berisiko | Simulasi, bukan infrastruktur aktual |

Catatan:
- Trivy D.3 menemukan 4 HIGH: 3 pola password/connection string latihan dan 1 false positive berupa URL contoh pada komentar index.php.
- Hasil Terraform D.1 berasal dari konfigurasi simulasi, bukan aset Terraform asli kelompok.
- Severity pada T-02 dan T-04 harus ditentukan dari hasil scan yang dilampirkan.

## 3. Temuan per Tingkat (Tabel 8)

| Sumber | CRITICAL | HIGH | MEDIUM | LOW |
|---|---:|---:|---:|---:|
| Trivy image | 0* | 0* | 0* | 0* |
| Trivy config D.1 simulasi | 0 | 7 | 4 | 2 |
| Secret D.2–D.3 | Belum direkap | 4 | Belum direkap | Belum direkap |
| Composer Audit | 0 advisory | 0 | 0 | 0 |
| Semgrep C.4 | Belum direkap | Belum direkap | Belum direkap | Belum direkap |

*Gunakan angka image dari hasil scan yang benar-benar dilampirkan. Jika hasil Trivy image yang digunakan berbeda, perbarui tabel ini.

## 4. Skor Kepatuhan (G.3)

Jumlah checklist Modul P12: 20 butir.

Skor kepatuhan dihitung dengan rumus:

Skor = jumlah butir lulus / 20 × 100%

Target minimal 90%, yaitu 18 dari 20 butir lulus.

| Keterangan | Hasil |
|---|---|
| Jumlah checklist | 20 |
| Target minimal | 18 butir |
| Jumlah lulus | Belum diverifikasi seluruhnya |
| Skor aktual | Menunggu verifikasi |
| Butir gagal | Menunggu verifikasi |

Skor final hanya ditetapkan setelah seluruh checklist Tabel 2 diperiksa menggunakan bukti yang tersedia.

## 5. Target vs Hasil Keamanan (Tabel 9)

| Indikator | Target | Hasil Pemeriksaan | Status |
|---|---|---|---|
| Vulnerability CRITICAL pada image | 0 | 5 | Belum memenuhi |
| Vulnerability HIGH pada image | Ditriase dan dimitigasi | 202 | Perlu triase |
| Vulnerability MEDIUM pada image | Ditriase sesuai risiko | 758 | Perlu triase |
| Vulnerability LOW pada image | Dicatat dan dipantau | 1.080 | Perlu evaluasi |
| Total vulnerability image | Diminimalkan | 2.079 | Perlu perbaikan |
| Secret nyata dalam repository | 0 | 4 temuan aturan custom Trivy, termasuk kredensial latihan dan false positive | Perlu validasi |
| Composer dependency advisory | 0 | Tidak ada advisory pada audit sebelumnya | Memenuhi |
| Semgrep blocking finding | 0 sebelum deployment | 5 temuan blocking | Belum memenuhi |
| Checklist keamanan | Minimal 18 dari 20 (90%) | Belum diverifikasi | Belum dinilai |
| Port database terbuka ke publik | 0 | Belum diverifikasi | Belum dinilai |
| MFA anggota repository | 100% | Belum diverifikasi | Belum dinilai |

Catatan:
- Hasil Trivy image menggunakan image `tb-app:24161562042-pinned`.
- Trivy melaporkan 2.079 vulnerability: 5 CRITICAL, 202 HIGH, 758 MEDIUM, dan 1.080 LOW.
- Temuan perlu ditriase berdasarkan paket, exploitability, ketersediaan perbaikan, dan relevansi runtime. Angka scan tidak otomatis berarti seluruh temuan merupakan risiko exploitable pada aplikasi.
- Temuan secret custom Trivy mencakup kredensial latihan dan satu false positive yang telah dijelaskan pada bagian risiko yang diterima.
- Status checklist, paparan port database, dan MFA perlu dikonfirmasi dengan bukti pemeriksaan aktual sebelum laporan final.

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

## 7. Prioritas Perbaikan untuk P13 (Tabel 10–11)

### Matriks Prioritas Perbaikan

| Prioritas | Temuan | Dampak | Effort | Rencana Perbaikan |
|---|---|---|---|---|
| P1 - Sangat Tinggi | 5 vulnerability CRITICAL pada image | Potensi risiko keamanan image | Sedang–Tinggi | Identifikasi paket terdampak, cek versi perbaikan, update dependency/base image, rebuild dan scan ulang |
| P1 - Sangat Tinggi | 5 temuan blocking Semgrep | Potensi kelemahan kode atau konfigurasi | Sedang | Review satu per satu, perbaiki temuan valid, dokumentasikan false positive, jalankan scan ulang |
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
| Review 5 temuan Semgrep | Anggota yang menangani code security | Log scan ulang dan dokumentasi keputusan tiap temuan |
| Mengamankan kredensial latihan | Anggota yang menangani secret/configuration security | Konfigurasi tanpa kredensial sensitif dan hasil secret scan |
| Verifikasi checklist, MFA, dan akses database | Anggota yang menangani audit/control security | Checklist dengan bukti dan screenshot pengaturan |
| Validasi temuan Terraform simulasi | Anggota yang menangani cloud/IaC security | Hasil pemeriksaan konfigurasi aktual atau catatan batas simulasi |

Catatan: Penanggung jawab di atas ditulis berdasarkan peran, bukan nama anggota. Kelompok perlu menetapkan nama sesuai pembagian tugas P13. Prioritas dapat berubah setelah triase dan validasi exploitability.

## 8. Jawaban Analisis G.7

### 1. Mengapa .dockerignore dan aturan bawaan Trivy bisa memberi rasa aman yang keliru? Apa bedanya daftar larangan dan daftar izin?

.dockerignore membatasi file yang dimasukkan ke build context, tetapi tidak otomatis menghapus secret dari Git repository atau image yang sudah dibuat. Aturan bawaan Trivy mendeteksi pola secret yang dikenal, tetapi tidak menjamin semua jenis secret terdeteksi. Daftar larangan memblokir pola yang diketahui berbahaya, sedangkan daftar izin hanya menerima pola yang secara eksplisit dinyatakan aman. Keduanya perlu dipadukan dengan review manual dan pengelolaan secret yang benar.

### 2. Mengapa pipeline memakai ignore-unfixed: true? Apa risikonya bila CRITICAL tanpa perbaikan dibiarkan, dan bagaimana kelompok memantaunya?

ignore-unfixed digunakan agar scan dapat memprioritaskan kerentanan yang sudah tersedia perbaikannya. Namun, kerentanan CRITICAL tanpa patch tetap memiliki risiko dan tidak boleh dianggap aman. Kelompok perlu mencatat CVE, memantau rilis patch, memperbarui base image, menjalankan scan berkala, dan membatasi eksposur layanan sampai risiko dapat dikurangi.

### 3. Digest membuat base image tidak berubah; Dependabot mengusulkan perubahan. Mengapa keduanya perlu dipasang bersama?

Digest memastikan build menggunakan image yang sama dan dapat direproduksi. Namun, digest yang terkunci dapat menjadi usang dan tetap membawa kerentanan. Dependabot mengusulkan pembaruan digest atau dependency agar perubahan dapat ditinjau dan diuji melalui CI. Keduanya diperlukan untuk menjaga konsistensi sekaligus pembaruan keamanan.

### 4. Anggota yang hanya memeriksa konfigurasi Render/Neon sebaiknya diberi peran apa? Mengapa ReadOnlyAccess AWS tetap bisa membaca isi bucket?

Anggota yang hanya melakukan pemeriksaan sebaiknya menggunakan peran Viewer atau Reader sesuai provider dan kebutuhan tugas, dengan hak akses minimum. ReadOnlyAccess AWS dapat mencakup izin membaca objek dan isi bucket, bukan hanya melihat konfigurasi. Karena itu, hak akses harus diperiksa berdasarkan kebijakan yang benar-benar diberikan, bukan hanya nama perannya.

EOF