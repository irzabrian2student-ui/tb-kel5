# Keputusan Solusi dan Biaya E-Learning SMK

**Kelompok:** 5  
**Nomor Kasus:** 5 – E-Learning SMK  
**Nama:** Muhamad Wildan Prakoso  
**NIM:** 24161562042  
**Peran:** Analis Solusi & Biaya

## 1. Cek Regulasi


Sistem E-Learning SMK direncanakan untuk sekitar 850 pengguna, terdiri dari 800 siswa dan 50 guru. Sistem mengelola data pengguna, materi, video, tugas, jawaban ujian, dan nilai sehingga perlindungan data menjadi kebutuhan utama.

| Aspek | Hal yang perlu diperhatikan |
|---|---|
| Klasifikasi PSE | Status dan kewajiban PSE sekolah perlu dikonfirmasi. |
| Lokasi data | Region layanan harus diperiksa sesuai ketentuan yang berlaku. |
| Perlindungan data | Terapkan kontrol akses dan perlindungan data pribadi. |
| Keamanan komunikasi | Gunakan HTTPS dan TLS. |
| Backup | Sediakan pencadangan dan prosedur pemulihan data. |

**Kesimpulan:** Klasifikasi penyelenggara sistem elektronik perlu dikonfirmasi terlebih dahulu. Pemilihan cloud harus memperhatikan ketentuan yang berlaku, keamanan, lokasi region, dan pencadangan.

## 2. Alternatif Solusi

Empat alternatif arsitektur yang dibandingkan:

| Alternatif | Jenis | Gambaran |
|---|---|---|
| Virtual Machine | IaaS | Aplikasi dijalankan pada VM; konfigurasi server dikelola sendiri. |
| Platform as a Service | PaaS | Aplikasi dijalankan pada platform terkelola agar pengelolaan server lebih sederhana. |
| Managed Kubernetes | CaaS | Container dikelola melalui cluster Kubernetes. |
| Serverless | FaaS / Serverless | Komputasi menyesuaikan permintaan dan kapasitas penggunaan. |

Provider pembanding adalah AWS dan Google Cloud.

| Komponen | AWS | Google Cloud |
|---|---|---|
| VM | Amazon EC2 | Compute Engine |
| Platform aplikasi | AWS App Runner | Cloud Run |
| Kubernetes | Amazon EKS | Google Kubernetes Engine |
| Database PostgreSQL | Amazon RDS | Cloud SQL |
| Object Storage | Amazon S3 | Cloud Storage |
| Load Balancer | Elastic Load Balancing | Cloud Load Balancing |

Semua alternatif perlu diuji kompatibilitasnya dengan aplikasi PHP 8.4, Apache, Docker, dan PostgreSQL 17. Object Storage dan Load Balancer merupakan bagian dari rancangan target yang perlu diintegrasikan.

## 3. Kriteria dan Bobot

Penilaian menggunakan skala 1–5 dengan enam kriteria berikut.

| Kriteria | Bobot | Alasan |
|---|---:|---|
| Skalabilitas | 30% | Menghadapi lonjakan pengguna saat ujian. |
| Kemudahan pengelolaan | 20% | Sistem dikelola satu guru TKJ dengan bantuan siswa. |
| Biaya operasional | 20% | Menyesuaikan anggaran sekolah. |
| Keamanan | 15% | Melindungi data siswa dan hasil ujian. |
| Ketersediaan | 10% | Mendukung kegiatan belajar dan ujian. |
| Backup dan pemulihan | 5% | Mengurangi risiko kehilangan data. |
| **Total** | **100%** | |

## 4. Matriks Keputusan

Skor dikalikan dengan bobot untuk memperoleh nilai akhir.

| Kriteria | Bobot | VM | PaaS | Kubernetes | Serverless |
|---|---:|---:|---:|---:|---:|
| Skalabilitas | 30% | 3 | 4 | 5 | 5 |
| Kemudahan pengelolaan | 20% | 2 | 5 | 2 | 4 |
| Biaya operasional | 20% | 3 | 4 | 2 | 3 |
| Keamanan | 15% | 3 | 4 | 4 | 4 |
| Ketersediaan | 10% | 3 | 4 | 4 | 4 |
| Backup dan pemulihan | 5% | 3 | 4 | 4 | 4 |
| **Nilai akhir** | **100%** | **2,80** | **4,20** | **3,50** | **4,10** |

Rumus: **Nilai akhir = Σ (bobot × skor)**.

PaaS memperoleh nilai tertinggi karena kemudahan pengelolaan dan nilai yang baik pada kriteria lainnya. Serverless unggul pada skalabilitas, tetapi biaya dan kompatibilitasnya perlu diperiksa berdasarkan pola penggunaan aplikasi.

## 5. Uji Kepekaan

Uji kepekaan dilakukan dengan mengubah bobot skalabilitas dari 30% menjadi 40% dan 20%, sementara bobot lain disesuaikan agar total tetap 100%.

| Alternatif | Bobot awal | Skalabilitas 40% | Skalabilitas 20% |
|---|---:|---:|---:|
| VM | 2,80 | 2,83 | 2,77 |
| PaaS | 4,20 | 4,17 | 4,23 |
| Kubernetes | 3,50 | 3,71 | 3,29 |
| Serverless | 4,10 | 4,23 | 3,97 |

**Kesimpulan:** PaaS unggul pada bobot awal dan ketika bobot skalabilitas diturunkan. Serverless menjadi alternatif terbaik ketika bobot skalabilitas dinaikkan menjadi 40%. Karena itu, PaaS dan Serverless perlu dikaji lebih lanjut.

## 6. Perbandingan Provider Cloud

Kebutuhan sistem:
- 800 siswa dan 50 guru (850 pengguna aktual).
- Pertumbuhan video sekitar 2 GB per bulan.
- Lonjakan akses saat ujian online.
- Database PostgreSQL 17 dan Object Storage.

Skenario perencanaan:

| Skenario | Pengguna | Keterangan |
|---|---:|---|
| A | 1.000 | Pembulatan ke atas dari jumlah pengguna aktual. |
| B | 10.000 | Skenario pertumbuhan dan pengujian kapasitas. |

Provider yang dibandingkan adalah AWS dan Google Cloud, dengan asumsi region Jakarta.

| Provider | Region |
|---|---|
| AWS | Asia Pacific (Jakarta), `ap-southeast-3` |
| Google Cloud | Jakarta, `asia-southeast2` |

Ketersediaan layanan dan konfigurasi di region tersebut tetap harus diperiksa saat implementasi.

## 7. Estimasi Biaya Infrastruktur

### 7.1 Asumsi

| Komponen | Asumsi |
|---|---|
| Operasional server | 24 jam per hari |
| Jam per bulan | 730 jam |
| Model pembayaran | On-Demand |
| Region | Jakarta |
| Database | PostgreSQL, 50 GB |
| Traffic video keluar | 100 GB per bulan |
| Pertumbuhan video | 2 GB per bulan |
| Backup video | Satu salinan terpisah |
| Mata uang | USD |

Estimasi ini merupakan perbandingan awal, bukan penawaran harga atau tagihan pasti.

### 7.2 Kapasitas Server

| Komponen | Skenario A | Skenario B |
|---|---:|---:|
| Pengguna perencanaan | 1.000 | 10.000 |
| Kebutuhan vCPU setelah headroom | 13 | 130 |
| Jumlah VM | 4 | 17 |
| vCPU per VM | 4 | 8 |
| Total vCPU | 16 | 136 |
| Perkiraan RAM total | 8 GB | 34 GB |

Spesifikasi VM yang tersedia dapat memiliki RAM lebih besar daripada hasil perhitungan. Kapasitas akhir harus divalidasi melalui pengujian beban.


### 7.3 Estimasi Compute

Harga per jam yang digunakan sebagai asumsi perhitungan:

| Provider | Tipe VM | vCPU | Harga per jam |
|---|---|---:|---:|
| AWS | c5.xlarge | 4 | US$0,196 |
| AWS | c5.2xlarge | 8 | US$0,392 |
| Google Cloud | e2-standard-4 | 4 | US$0,1802 |
| Google Cloud | e2-standard-8 | 8 | US$0,3604 |

| Skenario | AWS per bulan | Google Cloud per bulan |
|---|---:|---:|
| A – 1.000 pengguna | US$572,32 | US$526,18 |
| B – 10.000 pengguna | US$4.864,72 | US$4.472,56 |

### 7.4 Database dan Load Balancer

Asumsi database: sekitar 2 vCPU, RAM 8 GB, dan storage 50 GB.

| Komponen | AWS | Google Cloud |
|---|---:|---:|
| Database PostgreSQL | US$186,06/bulan | US$156,98/bulan |
| Load Balancer | US$16,43/bulan | US$18,25/bulan |

Biaya database dan Load Balancer merupakan perkiraan dasar. Konfigurasi High Availability, pemrosesan data, dan komponen tambahan dapat menambah biaya.

### 7.5 Storage, Backup, dan Traffic

Kebutuhan video selama satu tahun adalah 24 GB. Dengan satu salinan terpisah, total penyimpanan video dan salinannya menjadi 48 GB.

| Komponen tambahan | AWS | Google Cloud |
|---|---:|---:|
| Object Storage 48 GB | US$1,20 | US$0,96 |
| Backup database 50 GB | US$0,00* | US$4,00 |
| Traffic video 100 GB | US$0,00* | US$19,00 |
| **Total tambahan** | **US$1,20** | **US$23,96** |

\*Biaya nol adalah asumsi awal berdasarkan ketentuan alokasi transfer dan backup yang perlu diverifikasi pada kalkulator serta kebijakan harga resmi provider. Biaya aktual dapat berbeda menurut jenis traffic, region, dan pemakaian.

### 7.6 Rekapitulasi Biaya

| Skenario | Provider | Total per bulan | Total per tahun |
|---|---|---:|---:|
| A – 1.000 pengguna | AWS | US$776,01 | US$9.312,12 |
| A – 1.000 pengguna | Google Cloud | US$725,38 | US$8.704,56 |
| B – 10.000 pengguna | AWS | US$5.068,41 | US$60.820,92 |
| B – 10.000 pengguna | Google Cloud | US$4.671,76 | US$56.061,12 |

Google Cloud menghasilkan estimasi lebih rendah pada kedua skenario berdasarkan asumsi yang digunakan. Namun, angka tersebut belum mencakup seluruh biaya produksi, seperti disk server, monitoring, biaya operasi penyimpanan, pemrosesan Load Balancer, pajak, dan biaya jaringan lain.

**Batasan penting:** perhitungan biaya ini menggunakan konfigurasi VM, database, storage, dan Load Balancer sebagai pembanding infrastruktur. Angka ini bukan perbandingan harga langsung untuk seluruh alternatif PaaS, Kubernetes, dan Serverless. Harga harus diverifikasi kembali menggunakan kalkulator resmi provider sebelum keputusan pembelian.

## 8. Perbandingan Database PostgreSQL

Database menyimpan data siswa, guru, mata pelajaran, materi, tugas, ujian, jawaban, dan nilai. Dua layanan terkelola yang dibandingkan adalah Amazon RDS for PostgreSQL dan Google Cloud SQL for PostgreSQL.

| Kriteria | Amazon RDS PostgreSQL | Google Cloud SQL PostgreSQL |
|---|---|---|
| Teknologi | PostgreSQL | PostgreSQL |
| Backup otomatis | Tersedia | Tersedia |
| Ketersediaan tinggi | Multi-AZ | High Availability |
| Kapasitas | Dapat ditingkatkan | Dapat ditingkatkan |
| Integrasi | Ekosistem AWS | Ekosistem Google Cloud |
| Pemantauan | Layanan AWS | Layanan Google Cloud |

Keduanya dapat mendukung kebutuhan sistem. Kapasitas awal database diasumsikan 50 GB dan perlu divalidasi melalui pengujian. Pemilihan layanan mengikuti provider akhir dengan mempertimbangkan biaya, performa, keamanan, ketersediaan, dan kemudahan pengelolaan.

## 9. Perancangan Infrastruktur dan Arsitektur Sistem

Arsitektur target terdiri dari komponen berikut:

1. **DNS:** mengarahkan domain menuju aplikasi.
2. **Load Balancer:** mendistribusikan permintaan ke instance aplikasi.
3. **Application Server:** menjalankan aplikasi PHP 8.4, Apache, dan Docker.
4. **PostgreSQL 17:** menyimpan data terstruktur, termasuk jawaban ujian dan nilai.
5. **Object Storage:** menyimpan video, materi, dan file tugas.
6. **Backup:** menyediakan salinan database dan file penting untuk pemulihan.
7. **Monitoring:** memantau CPU, RAM, storage, jaringan, dan ketersediaan layanan.

### Alur Sistem

1. Pengguna mengakses portal melalui browser.
2. DNS mengarahkan domain ke layanan aplikasi.
3. Load Balancer meneruskan permintaan ke Application Server.
4. Aplikasi memproses permintaan sesuai hak akses pengguna.
5. Aplikasi membaca atau menyimpan data melalui PostgreSQL.
6. File dan video diakses melalui Object Storage.
7. Hasil pemrosesan dikirim kembali ke browser.

### Keamanan dan Ketersediaan

Keamanan direncanakan melalui HTTPS, autentikasi, pembatasan hak akses, firewall, perlindungan kredensial, backup berkala, dan monitoring. Skalabilitas dilakukan dengan menambah instance aplikasi berdasarkan hasil pengujian beban.

Rancangan ini merupakan arsitektur target. Integrasi Object Storage, konfigurasi Load Balancer, pengujian kapasitas, dan prosedur pemulihan harus dilakukan sebelum sistem digunakan pada lingkungan produksi.

## 10. Kesimpulan dan Rekomendasi

1. Sistem memiliki sekitar 850 pengguna aktual, yaitu 800 siswa dan 50 guru.
2. Perencanaan menggunakan skenario 1.000 dan 10.000 pengguna.
3. Empat alternatif yang dibandingkan adalah VM, PaaS, Managed Kubernetes, dan Serverless.
4. PaaS memperoleh nilai tertinggi pada matriks awal, yaitu 4,20.
5. Serverless dapat menjadi alternatif terbaik jika prioritas skalabilitas dinaikkan.
6. AWS dan Google Cloud sama-sama menyediakan layanan yang dapat mendukung sistem.
7. Berdasarkan asumsi estimasi biaya, Google Cloud menghasilkan biaya lebih rendah pada kedua skenario. Estimasi tersebut belum mencakup seluruh biaya produksi.

**Rekomendasi:** PaaS diprioritaskan untuk dikaji lebih lanjut karena nilai matriksnya tertinggi dan pengelolaannya lebih sederhana. Serverless tetap menjadi alternatif pembanding apabila skalabilitas menjadi prioritas utama.

Provider dan layanan akhir belum ditetapkan. Keputusan final perlu mempertimbangkan kompatibilitas aplikasi, hasil pengujian beban, keamanan, ketersediaan region, serta perhitungan biaya lengkap menggunakan kalkulator resmi provider.
docker compose -f docker-compose.yml -f docker-compose.otel.yml exec app apache2ctl -V

cat >> docs/keputusan.md <<'EOF'

## 11. P12 D.3 — Evaluasi Custom Secret Scan Trivy

### Hasil Pemindaian

Pemindaian dilakukan menggunakan Trivy 0.76.0 dengan custom rule pada file `trivy-secret.yaml`.

Hasil pemindaian menemukan 4 temuan dengan severity HIGH:

| File | Baris | Rule | Evaluasi |
|---|---:|---|---|
| docker-compose.yml | 18 | password-di-berkas | Password training dalam konfigurasi |
| docker-compose.yml | 9 | password-di-url-db | Password training dalam connection string |
| k8s/app.yaml | 83 | password-di-url-db | Password training dalam connection string |
| index.php | 9 | password-di-url-db | False positive, hanya contoh URL di komentar |

### Keputusan Risiko

1. Password training dalam docker-compose.yml diterima sementara untuk lingkungan lab lokal.
2. Connection string training dalam docker-compose.yml diterima sementara untuk lingkungan lab.
3. Connection string training dalam k8s/app.yaml diterima sementara untuk latihan Kubernetes.
4. Temuan pada index.php dinyatakan sebagai false positive karena berupa komentar contoh, bukan kredensial aktif.

### Mitigasi

- Password training tidak boleh digunakan pada akun atau layanan produksi.
- Jika password training pernah digunakan pada layanan nyata, kredensial harus segera dirotasi.
- Lingkungan produksi harus menggunakan environment variable, secret manager, atau mekanisme pengelolaan secret yang sesuai.
- Kredensial tidak boleh disimpan langsung dalam repository.
- Penghapusan secret dari file saat ini tidak menghapusnya dari riwayat Git.

### Kesimpulan

Custom secret scan berhasil mendeteksi pola password dan connection string yang tidak seluruhnya terdeteksi oleh aturan bawaan Trivy. Hasil pemindaian tetap memerlukan pemeriksaan manual untuk membedakan kredensial aktif dan false positive.

EOF