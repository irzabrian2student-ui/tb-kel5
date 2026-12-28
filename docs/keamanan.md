# Evaluasi Keamanan · Kelompok 5 · 2026-12-24 (P12)

## Anggota Kelompok 5

1. Amelia Surya Anisa — 24161562037
2. Mia Mei Luviani — 24161562020
3. Muhammad Wildan Prakoso — 24161562042
4. Irza Brian Prayoga — 24161562040

**Alat:** Trivy 0.76.0, Composer 2.10.3, PHPStan 2.3.1, Semgrep 1.182.1.

## 1. Ringkasan

Evaluasi keamanan dilakukan terhadap repository, image, konfigurasi, dan pipeline Kelompok 5. Pemindaian Trivy menemukan **2 kerentanan CRITICAL dan 144 HIGH** pada image. Composer Audit menemukan 0 advisories, sedangkan PHPStan level 5 tidak menemukan kesalahan. Semgrep menemukan 5 temuan yang perlu diperbaiki.

Pemindaian konfigurasi Terraform pengganti menemukan 3 temuan pada bucket-p4 dan 0 temuan pada db-dev. Pemeriksaan secret D.3 menghasilkan 4 temuan HIGH, terdiri dari 3 temuan konfigurasi aktual dan 1 false positive pada komentar kode. Pemeriksaan MFA memastikan Authenticator App aktif pada akun GitHub yang diperiksa, tetapi status MFA seluruh anggota belum diverifikasi.

## 2. Temuan Keamanan — G.1 (Tabel 7)

| ID | Gejala | Bukti | Penyebab dan dampak | Tingkat |
|---|---|---|---|---|
| T-01 | Berkas internal dapat diakses melalui HTTP | `/vendor/composer/installed.json`, `/composer.lock`, `/Dockerfile`, dan `/.github/workflows/ci.yml` menghasilkan HTTP 200 | Pembatasan akses berkas belum memadai sehingga informasi struktur aplikasi dan konfigurasi dapat diketahui pihak luar. | HIGH |
| T-02 | Informasi versi server terlihat | Header menampilkan Apache/2.4.72 dan PHP/8.4.29 | Informasi teknologi server dapat membantu penyerang menentukan eksploitasi yang sesuai. | LOW |
| T-03 | Image memiliki kerentanan perangkat lunak | Trivy image menemukan 2 CRITICAL dan 144 HIGH | Paket pada image memiliki kerentanan yang dapat meningkatkan risiko eksploitasi jika komponen rentan digunakan dan jalur serangannya tersedia. | CRITICAL |
| T-04 | Password atau connection string ditemukan dalam konfigurasi | Trivy D.3 menemukan 4 hasil HIGH: 2 di `docker-compose.yml`, 1 di `index.php` (false positive), dan 1 di `k8s/app.yaml` | Nilai konfigurasi sensitif ditulis langsung dalam berkas dan berisiko terekspos jika digunakan di lingkungan produksi. | HIGH |
| T-05 | Container berjalan sebagai root dan konfigurasi Kubernetes belum membatasi privilege | Apache berjalan sebagai root; Semgrep menemukan 4 kekurangan securityContext pada dua workload Kubernetes | Hak akses proses terlalu tinggi dan pembatasan privilege belum diterapkan secara lengkap. | HIGH |
| T-06 | GitHub Actions menggunakan tag yang dapat berubah | Semgrep menemukan `actions/checkout@v4` belum dipatok ke commit SHA | Integritas pipeline kurang terjamin karena versi action dapat berubah. | MEDIUM |
| T-07 | Logging bucket belum aktif | Trivy config menemukan AWS-0089 pada bucket-p4 | Aktivitas bucket tidak tercatat secara lengkap sehingga investigasi akses atau perubahan menjadi lebih sulit. | LOW |
| T-08 | Versioning dan customer-managed KMS key belum diterapkan | Trivy config menemukan AWS-0090 MEDIUM dan AWS-0132 HIGH | Pemulihan versi objek dan kontrol pengelolaan kunci enkripsi masih terbatas. | HIGH |

**Catatan temuan:**
- T-07 dan T-08 berasal dari pemindaian file Terraform pengganti di `~/p6-iac`, bukan salinan konfigurasi P6 asli.
- T-04 memiliki satu false positive pada komentar `index.php`.
- Token GitHub palsu pada D.2 merupakan token pengujian, bukan temuan kredensial produksi.

## 3. Temuan per Tingkat — G.2 (Tabel 8)

| Sumber | CRITICAL | HIGH | MEDIUM | LOW | Tingkat gabungan |
|---|---:|---:|---:|---:|---|
| Trivy image | 2 | 144 | — | — | Tinggi |
| Trivy config | 0 | 1 | 1 | 1 | Tinggi |
| Secret D.3 | 0 | 4* | 0 | 0 | Tinggi |
| Composer Audit | 0 | 0 | 0 | 0 | Rendah |
| PHPStan level 5 | 0 | 0 | 0 | 0 | Rendah |
| Semgrep p/default | — | — | — | — | 5 temuan blocking, tingkat belum diklasifikasikan |
| Checklist keamanan A | — | — | — | — | 4 lulus, 7 gagal/belum memenuhi, 9 belum diperiksa |

\* Empat hasil D.3 terdiri dari tiga temuan konfigurasi aktual dan satu false positive pada komentar `index.php`. Token palsu D.2 tidak dihitung sebagai temuan aktif karena merupakan token uji. Penghapusan dan pencabutan token tetap perlu dipastikan.

Catatan: Hasil checklist merupakan status pemeriksaan, bukan jumlah kerentanan baru. Temuan yang sama tidak dijumlahkan kembali.

## 4. Skor Kepatuhan

**Skor sementara: 4 dari 20 butir = 20%.**

Rumus: Jumlah butir lulus / 20 × 100%.

Target kepatuhan: minimal 18 dari 20 butir atau 90%.

- **Lulus:** 4 butir (#2, #3, #11, #19).
- **Gagal/belum memenuhi:** 7 butir (#1, #4, #5, #6, #7, #8, #20).
- **Belum diperiksa/dipastikan:** 9 butir (#9, #10, #12, #13, #14, #15, #16, #17, #18).

Skor masih sementara karena sembilan butir belum diverifikasi.

## 5. Target vs Hasil — G.4 (Tabel 9)

| Metrik | Target | Hasil | Selisih | Status | Sumber |
|---|---|---|---|---|---|
| CVE CRITICAL di image | 0 | 2 | +2 | Belum tercapai | Trivy image 0.76.0 |
| CVE HIGH di image | Ada rencana penanganan | 144 | 144 perlu ditindaklanjuti | Perlu perbaikan | Trivy image 0.76.0 |
| Kepatuhan konfigurasi | ≥90% | 20% sementara | -70 poin persentase | Belum tercapai | Checklist A |
| Port DB terbuka ke internet | 0 | Port 5432 tidak dipublikasikan pada Compose lokal | 0 pada pengujian lokal | Lulus untuk lab lokal; produksi belum diverifikasi | Checklist A butir 11 |
| Akun dengan MFA | 100% anggota | 1 akun terkonfirmasi aktif; 3 anggota belum diverifikasi | Belum dapat dihitung | Belum terverifikasi seluruh anggota | Checklist A butir 16–17 |
| Secret di repository | 0 | 4 hasil D.3, termasuk 1 false positive; 3 temuan konfigurasi aktual | 3 temuan aktual perlu ditangani | Belum tercapai | Trivy secret D.3 |
| Dependensi rentan | 0 advisories Composer | 0 advisories | 0 | Tercapai untuk Composer | Composer Audit |
| Waktu perbaikan | CRITICAL ≤3 hari; HIGH ≤14 hari | Belum tersedia data waktu penyelesaian | Belum dapat dihitung | Belum dapat dinilai | Catatan tanggal temuan dan perbaikan |

Catatan: Hasil 0 Composer advisories tidak menghapus temuan kerentanan pada image karena keduanya berasal dari pemeriksaan yang berbeda.

## 6. Risiko yang Diterima

| Temuan | Keputusan | Alternatif yang ditolak | Akibat |
|---|---|---|---|
| AWS-0089 – Logging bucket tidak aktif (LOW) | Terima risiko sementara, dengan syarat bucket hanya untuk development/lab LocalStack dan tidak menyimpan data pribadi | Mengaktifkan logging pada lingkungan lab | Aktivitas bucket belum tercatat secara lengkap |
| AWS-0090 – Versioning belum aktif (MEDIUM) | Perbaiki pada P14 E.7 | Membiarkan objek tanpa riwayat versi | Objek yang terhapus atau berubah tidak sengaja lebih sulit dipulihkan |
| AWS-0132 – Customer-managed KMS key belum digunakan (HIGH) | Perbaiki pada P14 E.7 dengan mempertimbangkan biaya KMS | Tetap menggunakan enkripsi default | Kontrol pengelolaan kunci dan audit lebih terbatas |

## 7. Prioritas P13 — G.5

### Tabel 10. Prioritas berdasarkan Kuadran

| ID Temuan | Kuadran | Jenis optimasi P13 | Rencana |
|---|---|---|---|
| T-01 | Dampak tinggi · usaha rendah | Hardening | Batasi akses HTTP terhadap berkas internal dan pastikan hanya berkas aplikasi yang boleh diakses. |
| T-02 | Dampak rendah · usaha rendah | Hardening | Sembunyikan informasi versi Apache dan PHP pada response header. |
| T-03 | Dampak tinggi · usaha tinggi | Hardening | Evaluasi paket rentan, perbarui base image dan dependensi yang memiliki versi perbaikan, kemudian lakukan build dan scan ulang. |
| T-04 | Dampak tinggi · usaha rendah | Hardening | Pindahkan password dan connection string ke environment variable atau secret manager. |
| T-05 | Dampak tinggi · usaha sedang | Hardening | Jalankan container sebagai non-root dan lengkapi `runAsNonRoot` serta `allowPrivilegeEscalation: false` pada Kubernetes. |
| T-06 | Dampak tinggi · usaha rendah | Hardening | Pin `actions/checkout` menggunakan commit SHA penuh dan periksa permission workflow. |
| T-07 | Dampak rendah · usaha rendah | Hardening | Aktifkan bucket logging jika bucket digunakan di lingkungan produksi. |
| T-08 | Dampak tinggi · usaha sedang/tinggi | Hardening | Aktifkan versioning dan evaluasi penggunaan customer-managed KMS key sesuai kebutuhan serta biaya. |

Catatan: Kuadran merupakan prioritas awal berdasarkan perkiraan usaha dan dampak. Temuan CRITICAL yang memiliki versi perbaikan dan terekspos melalui jalur internet harus didahulukan.

### Tabel 11. Rencana Perbaikan per Anggota

| No. | ID Temuan | Kuadran | Jenis optimasi P13 | Rencana perbaikan | Ukuran sebelum (alat · angka) | Target | NIM |
|---:|---|---|---|---|---|---|---|
| 1 | T-04, T-05 | Dampak tinggi · usaha rendah/sedang | Hardening | Menangani temuan secret konfigurasi dan memperbaiki privilege container serta Kubernetes securityContext. | Trivy D.3: 3 temuan konfigurasi aktual; Semgrep: 4 temuan securityContext; proses Apache berjalan sebagai root. | Tidak ada secret konfigurasi yang terekspos; container berjalan non-root; seluruh securityContext wajib diterapkan. | 24161562037 |
| 2 | T-01, T-02 | Dampak tinggi/rendah · usaha rendah | Hardening | Menyusun analisis temuan, mengusulkan pembatasan akses berkas internal, dan menyembunyikan informasi versi server. | Checklist A: 4 berkas internal HTTP 200; header menampilkan Apache/2.4.72 dan PHP/8.4.29. | Berkas internal tidak dapat diakses melalui HTTP; informasi versi server tidak ditampilkan. | 24161562020 |
| 3 | T-03 | Dampak tinggi · usaha tinggi | Hardening | Mengidentifikasi paket rentan, memperbarui dependensi dan image yang memiliki versi perbaikan, lalu menjalankan Trivy kembali. | Trivy image: 2 CRITICAL dan 144 HIGH. | 0 CRITICAL dan jumlah HIGH berkurang sesuai hasil scan ulang. | 24161562042 |
| 4 | T-06 | Dampak tinggi · usaha rendah | Hardening | Memperbaiki konfigurasi CI dengan mematok GitHub Actions ke commit SHA penuh serta menguji ulang pipeline. | Semgrep: 1 temuan mutable tag `actions/checkout@v4`. | Tidak ada GitHub Action yang menggunakan tag mutable tanpa pin SHA. | 24161562040 |

**Pembagian tanggung jawab anggota:**
- Amelia Surya Anisa — CI Security Scan dan hardening konfigurasi.
- Mia Mei Luviani — analisis temuan dan penyusunan laporan G.
- Muhammad Wildan Prakoso — Dependabot dan pembaruan dependensi.
- Irza Brian Prayoga — konfigurasi CI dan pengujian pipeline.

**Catatan akhir:** Rencana pada Tabel 11 merupakan penugasan perbaikan untuk P13, bukan bukti bahwa perbaikannya sudah selesai. Hasil akhir harus dibuktikan dengan scan ulang dan pengujian setelah perubahan.
## 8. G.7 Pertanyaan dan Jawaban

### 1. Dari T-01 dan D.2: Mengapa `.dockerignore` dan aturan bawaan Trivy sama-sama bisa memberi rasa aman yang keliru? Apa bedanya daftar larangan dan daftar izin?

`.dockerignore` hanya mengecualikan file atau direktori tertentu dari Docker build context. Jika file sensitif tidak dicantumkan dalam `.dockerignore`, file tersebut masih dapat masuk ke build context dan berpotensi ikut tersalin ke image apabila instruksi Dockerfile mengizinkannya.

Sementara itu, aturan bawaan Trivy hanya mendeteksi rahasia berdasarkan pola dan jenis secret yang dikenali. Password biasa atau format rahasia yang tidak sesuai pola deteksi dapat tidak terdeteksi. Oleh karena itu, hasil pemindaian tanpa temuan bukan jaminan bahwa seluruh rahasia sudah aman.

Perbedaan kedua pendekatan tersebut:

- **Deny list (daftar larangan):** semua file atau objek diperbolehkan secara default, kecuali yang secara khusus dilarang.
- **Allow list (daftar izin):** hanya file atau objek yang secara eksplisit diizinkan yang boleh digunakan.

Allow list umumnya lebih ketat karena membatasi penggunaan hanya pada objek yang telah disetujui. Keduanya tetap perlu dikombinasikan dengan pemeriksaan isi image dan secret scanning.

### 2. F.5: Mengapa pipeline memakai `ignore-unfixed: true`? Apa risikonya bila CRITICAL tanpa perbaikan (T-03) dibiarkan, dan bagaimana kelompok memantaunya?

Opsi `ignore-unfixed: true` digunakan agar hasil pemindaian pipeline lebih berfokus pada kerentanan yang sudah memiliki versi perbaikan. Dengan demikian, tim dapat memprioritaskan pembaruan yang dapat segera dilakukan.

Namun, opsi tersebut tidak menghilangkan atau memperbaiki kerentanan yang belum memiliki patch. Kerentanan CRITICAL yang belum memiliki perbaikan tetap berisiko dimanfaatkan penyerang.

Kelompok perlu melakukan pemantauan dengan cara:

1. Mencatat seluruh CVE CRITICAL yang belum memiliki perbaikan.
2. Memantau pembaruan database Trivy dan advisori keamanan resmi.
3. Memeriksa ketersediaan versi paket atau base image yang sudah diperbaiki.
4. Melakukan pemindaian ulang setelah image atau dependency diperbarui.
5. Mempertimbangkan mitigasi sementara apabila patch belum tersedia.

Dengan demikian, `ignore-unfixed: true` hanya mengatur penyaringan hasil pipeline, bukan berarti kerentanan tersebut sudah aman.

### 3. B.4 vs F.3: Digest membuat base image tidak berubah; Dependabot mengusulkan perubahan. Mengapa keduanya perlu dipasang bersama?

Digest digunakan untuk mengunci base image berdasarkan identitas konten yang spesifik. Dengan demikian, proses build menggunakan image yang sama dan hasil build lebih konsisten serta dapat direproduksi.

Dependabot membantu mendeteksi dan mengusulkan pembaruan dependency atau image ketika tersedia versi baru, termasuk pembaruan yang berkaitan dengan keamanan.

Keduanya saling melengkapi:

- **Digest:** menjaga konsistensi dan mencegah perubahan image secara tidak terduga.
- **Dependabot:** membantu memantau pembaruan dan mengusulkan perubahan versi.

Dengan kombinasi keduanya, kelompok dapat mempertahankan kestabilan build sekaligus tetap memperoleh informasi pembaruan keamanan. Setiap usulan pembaruan perlu diperiksa dan diuji sebelum diterapkan.

### 4. Konsep (slide 7): Anggota yang hanya memeriksa konfigurasi Render/Neon sebaiknya diberi peran apa? Di provider: Reader, ReadOnlyAccess, atau Viewer; mengapa ReadOnlyAccess AWS tetap bisa membaca isi bucket?

Anggota yang hanya bertugas memeriksa konfigurasi Render atau Neon sebaiknya diberikan peran **Viewer** atau **Reader**, sesuai dengan sistem peran yang tersedia pada masing-masing provider.

Peran tersebut bertujuan memberikan akses untuk melihat informasi yang diperlukan tanpa memberikan izin mengubah konfigurasi atau sumber daya.

Pada AWS, kebijakan `ReadOnlyAccess` tidak selalu berarti pengguna hanya dapat melihat tampilan konfigurasi. Kebijakan tersebut dapat mencakup izin membaca objek S3, seperti `s3:GetObject`, bergantung pada cakupan izin yang diberikan. Akibatnya, pengguna berpotensi membaca isi bucket meskipun tidak memiliki izin untuk mengubah objek.

Karena itu, hak akses harus diberikan berdasarkan prinsip **least privilege**, yaitu hanya memberikan izin minimum yang benar-benar diperlukan untuk menjalankan tugas.

### 5. Konsep (slide 8): Sebutkan dua bukti Zero Trust di deployment kelompok (petunjuk: butir 12, 14, 16).

Dua kontrol yang diharapkan sebagai bukti penerapan prinsip Zero Trust pada deployment kelompok adalah:

1. **Koneksi database produksi menggunakan TLS.** Koneksi database harus menggunakan enkripsi, misalnya melalui parameter `sslmode=require`. Untuk verifikasi sertifikat dan identitas server yang lebih kuat, dapat digunakan `sslmode=verify-full` dengan konfigurasi sertifikat yang sesuai.
2. **Password database produksi dikelola secara aman.** Password menggunakan nilai yang kuat dan disimpan sebagai environment variable atau secret pada platform deployment, bukan ditulis langsung di repository.

MFA pada akun GitHub juga merupakan kontrol tambahan yang mendukung prinsip Zero Trust karena membantu memastikan identitas pengguna saat melakukan autentikasi.

Namun, berdasarkan hasil pemeriksaan kelompok, MFA baru terkonfirmasi aktif pada akun yang diperiksa. Status MFA seluruh anggota serta konfigurasi database produksi masih perlu diverifikasi. Oleh karena itu, kontrol tersebut tidak boleh dinyatakan sudah diterapkan sepenuhnya tanpa bukti pemeriksaan.

### 6. Konsep (slide 11): Bila bucket P6 memakai customer managed key (AWS-0132), apa yang terjadi saat objek dibaca, dan apa yang tercatat di audit log?

Jika bucket S3 menggunakan customer managed key dari AWS KMS, proses pembacaan objek terenkripsi memerlukan izin untuk membaca objek dan menggunakan kunci untuk proses dekripsi.

Secara umum, prosesnya adalah:

1. Pengguna atau aplikasi meminta objek melalui operasi `GetObject` pada S3.
2. AWS memeriksa izin akses terhadap objek dan izin penggunaan KMS.
3. KMS memproses kebutuhan dekripsi menggunakan izin yang sesuai, seperti `kms:Decrypt`.
4. Jika seluruh izin terpenuhi, objek dapat dibaca. Jika izin tidak mencukupi, akses akan ditolak.

Aktivitas tersebut dapat tercatat pada audit log CloudTrail, antara lain:

- **S3 `GetObject`:** mencatat aktivitas pembacaan objek apabila S3 data events telah diaktifkan untuk bucket terkait.
- **KMS `Decrypt`:** mencatat aktivitas dekripsi melalui AWS KMS.

Pencatatan harus dikonfigurasi dengan benar. Mengaktifkan CloudTrail secara umum saja tidak otomatis berarti seluruh aktivitas pembacaan objek S3 sudah tercatat sebagai data events.

### 7. Konsep (slide 12, cek cepat slide 20 nomor 1): Rancang aturan agar database hanya menerima port 5432 dari security group aplikasi. Mana yang stateful, security group atau NACL?

Aturan keamanan yang dirancang adalah:

- **Inbound database:** mengizinkan TCP port `5432` hanya dari ID Security Group aplikasi.
- Tidak menggunakan `0.0.0.0/0` sebagai sumber akses database.
- Tidak membuka port PostgreSQL secara langsung ke internet.
- Outbound diatur sesuai kebutuhan komunikasi aplikasi dan kebijakan keamanan.
- Akses database hanya diberikan kepada sumber yang memang membutuhkan koneksi.

Dengan aturan tersebut, database hanya menerima koneksi PostgreSQL dari sumber yang menggunakan Security Group aplikasi yang telah ditentukan.

Perbedaan sifat kedua kontrol jaringan:

- **Security Group bersifat stateful:** koneksi balasan otomatis diizinkan untuk koneksi yang sudah dibuat dan diizinkan.
- **Network ACL (NACL) bersifat stateless:** aturan inbound dan outbound harus diatur secara terpisah, termasuk untuk lalu lintas balasan.

Oleh karena itu, Security Group dapat digunakan untuk membatasi sumber koneksi database berdasarkan Security Group aplikasi.

### 8. Konsep (slide 13): Petakan setiap temuan Tabel 7 ke risiko OWASP Top 10:2025 (A01–A10).

Pemetaan temuan dilakukan berdasarkan karakteristik dan dampak masing-masing risiko. Tidak semua temuan infrastruktur harus dipaksakan masuk ke kategori OWASP apabila tidak memiliki hubungan langsung.

| Temuan | Pemetaan OWASP Top 10:2025 | Alasan |
|---|---|---|
| T-01 – File internal atau sensitif dapat diakses | A01 – Broken Access Control | File yang seharusnya dibatasi dapat diakses tanpa kontrol akses yang memadai. |
| T-02 – Header menampilkan versi Apache/PHP | A02 – Security Misconfiguration | Konfigurasi server membocorkan informasi versi yang tidak diperlukan pengguna. |
| T-03 – CVE pada base image | A03 – Software Supply Chain Failures | Komponen pada image memiliki kerentanan keamanan yang dapat memengaruhi aplikasi. |
| T-04 – Password tertulis pada konfigurasi | A02 – Security Misconfiguration | Informasi sensitif dikelola secara tidak aman dengan menuliskannya langsung pada file konfigurasi. |
| T-05 – Container berjalan sebagai root dan securityContext belum lengkap | A02 – Security Misconfiguration | Konfigurasi keamanan container belum menerapkan pembatasan hak akses secara memadai. |
| T-06 – GitHub Action menggunakan mutable tag | A03 – Software Supply Chain Failures | Dependency pipeline belum dikunci ke identitas kode yang tetap sehingga berisiko berubah tanpa pemeriksaan. |
| Temuan Semgrep – securityContext Kubernetes belum lengkap | A02 – Security Misconfiguration | Pengaturan keamanan container belum menerapkan seluruh pembatasan yang diperlukan. |
| AWS-0089 – Logging bucket belum aktif | A09 – Security Logging and Alerting Failures | Aktivitas pada bucket lebih sulit dipantau dan diaudit apabila logging yang diperlukan tidak diaktifkan. |
| AWS-0090 – Versioning bucket belum aktif | Tidak ada pemetaan langsung | Versioning berkaitan dengan pemulihan objek dan perlindungan terhadap penghapusan atau perubahan data, bukan kegagalan kriptografi secara langsung. |
| AWS-0132 – Customer-managed KMS key belum digunakan | Tidak ada pemetaan langsung tanpa bukti kegagalan enkripsi | Tidak menggunakan customer-managed key tidak otomatis berarti objek tidak terenkripsi. A04 relevan apabila ditemukan kegagalan atau kelemahan nyata pada perlindungan kriptografi dan pengelolaan kunci. |

**Kesimpulan:** Pemetaan OWASP digunakan untuk membantu mengelompokkan risiko keamanan aplikasi dan infrastrukturnya. Temuan yang tidak memiliki hubungan langsung dengan kategori OWASP tetap dicatat sebagai risiko keamanan tersendiri dan tetap perlu ditangani berdasarkan tingkat dampaknya.