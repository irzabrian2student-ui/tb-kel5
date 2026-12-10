# Analisis Kebutuhan Sistem E-Learning SMK

**Kelompok 5 — Kasus 5**

**Analis Kebutuhan:** Mia Mei Luviani  
**NIM:** 24161562020

## 1. Gambaran Sistem

Sistem E-Learning SMK digunakan untuk mendukung kegiatan pembelajaran secara daring. Sistem menyediakan materi pembelajaran, video, pengumpulan tugas, dan pelaksanaan ujian online.

Berdasarkan studi kasus pada Modul P09, sistem digunakan oleh sekitar 800 siswa dan 50 guru. Materi video bertambah sekitar 2 GB setiap bulan. Beban tertinggi terjadi ketika ujian online berlangsung, karena ratusan siswa dapat login dan mengirimkan jawaban pada waktu yang hampir bersamaan.

Sistem dikelola oleh satu guru TKJ dengan bantuan siswa. Oleh karena itu, sistem perlu mudah dikelola, mampu menghadapi lonjakan pengguna, dan menjaga agar jawaban ujian tidak hilang.

## 2. Analisis Workload

### 2.1 Lima Pertanyaan Workload

1. **Jenis workload:** Web. Sistem diakses melalui browser untuk login, melihat materi, mengunduh atau memutar video, mengumpulkan tugas, dan mengerjakan ujian.

2. **Pola beban:** Lonjakan (*spike*). Penggunaan normal cenderung lebih rendah, tetapi meningkat tajam ketika ujian online dilaksanakan.

3. **Waktu beban puncak:** Ketika guru membuka ujian dan siswa mulai login serta mengirimkan jawaban. Untuk perhitungan, diasumsikan beban puncak mencapai 100% pengguna bersamaan dan beban normal 10%. Dengan asumsi tersebut, rasio puncak terhadap normal adalah 10:1.

4. **Sumber daya yang berpotensi menjadi bottleneck:** CPU dan jaringan. CPU dapat terbebani oleh banyak permintaan login dan pengiriman jawaban. Jaringan dapat menjadi kendala ketika banyak siswa mengakses video atau materi secara bersamaan. Penyimpanan dan database juga perlu dipantau agar data tugas serta jawaban ujian tersimpan dengan baik.

5. **Strategi kapasitas:** Menggunakan *auto scaling* untuk menambah kapasitas aplikasi saat jumlah pengguna meningkat. Antrean (*queue*) dapat dipertimbangkan untuk memproses pekerjaan yang tidak harus diselesaikan secara langsung. Pengiriman jawaban ujian tetap harus mendapat konfirmasi penyimpanan agar tidak hilang.

### 2.2 Asumsi dan Data Pengukuran

Perhitungan berikut menggunakan data studi kasus dan asumsi sementara. Nilai pengukuran CPU dan RAM aplikasi P8 perlu diperbarui menggunakan hasil `docker stats`, sedangkan RPS perlu diperbarui menggunakan hasil pengujian `ab`.

| Parameter | Nilai | Keterangan |
|---|---:|---|
| Jumlah siswa | 800 | Data studi kasus |
| Jumlah guru | 50 | Data studi kasus |
| Pertumbuhan video | 2 GB/bulan | Data studi kasus |
| Persentase pengguna bersamaan saat puncak | 100% | Asumsi skenario ujian |
| Persentase pengguna bersamaan saat normal | 10% | Asumsi untuk perbandingan beban |
| Jeda antar-request | 5 detik | Asumsi sesuai contoh modul |
| Waktu CPU per request | 50 ms (0,05 detik) | Asumsi jika data P8 belum tersedia |
| RAM aplikasi saat dibebani | 600 MB | Asumsi sementara; perlu diganti hasil `docker stats` |
| RAM sistem operasi | 500 MB | Perkiraan sesuai modul |
| Ukuran satu halaman | 200 KB | Asumsi sementara; perlu diperiksa melalui DevTools Network |
| Headroom | 30% | Mengikuti ketentuan modul |
| Periode penyimpanan | 1 tahun | Periode perhitungan kebutuhan disk |

Rumus waktu CPU per request berdasarkan modul:

**Waktu CPU per request = (CPU% ÷ 100) ÷ RPS**

Jika data P8 belum lengkap, digunakan asumsi 50 ms atau 0,05 detik per request. Nilai RAM aplikasi 600 MB dan ukuran halaman 200 KB juga masih berupa asumsi, bukan hasil pengukuran.

## 3. Perhitungan Kebutuhan Sistem

Perhitungan dilakukan untuk dua skenario, yaitu 1.000 pengguna dan 10.000 pengguna. Diasumsikan seluruh pengguna aktif secara bersamaan pada kondisi puncak.

### 3.1 Skenario 1.000 Pengguna

**1. Pengguna bersamaan**

1.000 × 100% = **1.000 pengguna**.

**2. Request per detik (RPS)**

1.000 ÷ 5 detik = **200 RPS**.

**3. Kebutuhan vCPU kerja**

200 × 0,05 detik = **10 vCPU**.

**4. Kebutuhan vCPU dengan headroom 30%**

10 × 1,3 = **13 vCPU**.

Karena kebutuhan melebihi 8 vCPU per mesin, kapasitas dibagi menjadi:

4 mesin × 4 vCPU = **16 vCPU**.

**5. Kebutuhan RAM**

(RAM aplikasi + RAM sistem operasi) × 1,3

(600 MB + 500 MB) × 1,3 = **1.430 MB**.

Dibulatkan menjadi 2 GB per mesin.

Untuk 4 mesin:

4 × 2 GB = **8 GB RAM**.

**6. Kebutuhan disk satu tahun**

Pertumbuhan video selama satu tahun:

2 GB × 12 bulan = **24 GB**.

Dengan cadangan backup dua kali:

24 GB × 2 = **48 GB**.

Jadi, kebutuhan penyimpanan video beserta backup diperkirakan **48 GB**.

**7. Bandwidth puncak**

Rumus:

Bandwidth = RPS × ukuran halaman (KB) × 8 ÷ 1.000

200 × 200 KB × 8 ÷ 1.000 = **320 Mbps**.

Jadi, perkiraan bandwidth puncak adalah **320 Mbps**.

### 3.2 Skenario 10.000 Pengguna

**1. Pengguna bersamaan**

10.000 × 100% = **10.000 pengguna**.

**2. Request per detik (RPS)**

10.000 ÷ 5 detik = **2.000 RPS**.

**3. Kebutuhan vCPU kerja**

2.000 × 0,05 detik = **100 vCPU**.

**4. Kebutuhan vCPU dengan headroom 30%**

100 × 1,3 = **130 vCPU**.

Kapasitas dibagi menjadi:

17 mesin × 8 vCPU = **136 vCPU**.

**5. Kebutuhan RAM**

(RAM aplikasi + RAM sistem operasi) × 1,3

(600 MB + 500 MB) × 1,3 = **1.430 MB**.

Dibulatkan menjadi 2 GB per mesin.

Untuk 17 mesin:

17 × 2 GB = **34 GB RAM**.

**6. Kebutuhan disk satu tahun**

Pertumbuhan video selama satu tahun:

2 GB × 12 bulan = **24 GB**.

Dengan cadangan backup dua kali:

24 GB × 2 = **48 GB**.

Jadi, kebutuhan penyimpanan video beserta backup diperkirakan **48 GB**.

**7. Bandwidth puncak**

Rumus:

Bandwidth = RPS × ukuran halaman (KB) × 8 ÷ 1.000

2.000 × 200 KB × 8 ÷ 1.000 = **3.200 Mbps**.

Jadi, perkiraan bandwidth puncak adalah **3.200 Mbps**.

### 3.3 Ringkasan Kebutuhan

| Kebutuhan | 1.000 Pengguna | 10.000 Pengguna |
|---|---:|---:|
| Pengguna bersamaan | 1.000 | 10.000 |
| Request per detik | 200 RPS | 2.000 RPS |
| vCPU kerja sebelum headroom | 10 vCPU | 100 vCPU |
| vCPU setelah headroom | 16 vCPU | 136 vCPU |
| Jumlah mesin | 4 mesin | 17 mesin |
| RAM perkiraan total | 8 GB | 34 GB |
| Disk video 1 tahun + backup | 48 GB | 48 GB |
| Bandwidth puncak perkiraan | 320 Mbps | 3.200 Mbps |

**Catatan Perhitungan:**

1. Persentase pengguna bersamaan 100%, jeda request 5 detik, waktu CPU 50 ms, RAM aplikasi 600 MB, dan ukuran halaman 200 KB merupakan asumsi sementara untuk perhitungan awal.
2. RAM aplikasi perlu diganti dengan hasil pengukuran `docker stats` dari aplikasi P8 jika data sudah tersedia.
3. Ukuran halaman perlu diperiksa melalui tab Network pada DevTools browser.
4. Kebutuhan disk 48 GB hanya menghitung pertumbuhan video selama satu tahun beserta cadangan backup. Data awal, database, tugas, dan jawaban ujian belum termasuk karena ukurannya belum tersedia.
5. Perhitungan bandwidth menggunakan ukuran halaman 200 KB. Perhitungan ini belum memasukkan seluruh lalu lintas video streaming.
6. Perhitungan merupakan estimasi kapasitas awal dan perlu divalidasi dengan pengukuran aplikasi P8 serta pengujian beban.

## 4. Target Layanan

Target layanan yang diusulkan untuk sistem E-Learning SMK adalah:

1. **Uptime:** Minimal 99,9% per bulan.
2. **Latency:** Waktu respons halaman utama dan halaman materi memiliki persentil ke-95 (p95) di bawah 2 detik pada kondisi beban normal.
3. **Pengiriman jawaban ujian:** Sistem memberikan konfirmasi setelah jawaban berhasil disimpan.
4. **Keamanan akses:** Pengguna harus login sebelum mengakses fitur sesuai perannya.
5. **Perlindungan data:** Data siswa, nilai, tugas, dan jawaban ujian harus dilindungi dari akses yang tidak berwenang.

Target tersebut merupakan sasaran desain yang perlu diuji, bukan klaim bahwa sistem sudah mencapainya.

## 5. Kebutuhan Fungsional

1. Sistem menyediakan fitur login untuk siswa dan guru.
2. Guru dapat menambahkan, mengubah, dan menghapus materi pembelajaran.
3. Siswa dapat melihat materi dan mengakses video pembelajaran.
4. Siswa dapat mengumpulkan tugas melalui sistem.
5. Guru dapat membuat dan mengelola ujian online.
6. Siswa dapat mengerjakan ujian dan mengirimkan jawaban.
7. Sistem menyimpan jawaban ujian dan memberikan konfirmasi pengiriman.
8. Guru dapat melihat hasil tugas dan nilai ujian siswa.

## 6. Kesimpulan

Sistem E-Learning SMK memiliki karakteristik workload web dengan pola beban lonjakan, terutama ketika ujian online berlangsung. Sistem perlu dirancang agar mampu menangani banyak pengguna yang login dan mengirimkan jawaban secara bersamaan.

Berdasarkan estimasi awal, kebutuhan untuk skenario 1.000 pengguna adalah 16 vCPU dan 8 GB RAM. Sementara itu, untuk skenario 10.000 pengguna dibutuhkan sekitar 136 vCPU dan 34 GB RAM. Kebutuhan penyimpanan video selama satu tahun beserta backup diperkirakan 48 GB. Bandwidth puncak berdasarkan asumsi ukuran halaman 200 KB diperkirakan sebesar 320 Mbps untuk 1.000 pengguna dan 3.200 Mbps untuk 10.000 pengguna.

Seluruh angka tersebut masih perlu divalidasi menggunakan pengukuran aplikasi P8, pengujian beban, serta data penyimpanan yang lebih lengkap.

Hasil analisis kebutuhan ini menjadi dasar bagi anggota yang mengerjakan analisis solusi dan biaya serta perancangan arsitektur sistem.
