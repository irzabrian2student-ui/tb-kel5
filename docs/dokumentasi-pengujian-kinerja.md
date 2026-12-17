# Dokumentasi Pengujian Kinerja Sistem E-Learning SMK

## 1. Identitas Pengujian

- Kelompok: 5
- Nama: Wildan
- Peran: Penguji Kinerja
- Tools: Grafana k6
- Aplikasi: E-Learning SMK
- Lingkungan: Docker Compose lokal
- Database: PostgreSQL 17

## 2. Tujuan Pengujian

Pengujian kinerja dilakukan untuk mengetahui kemampuan aplikasi E-Learning SMK dalam menangani permintaan pengguna secara bersamaan.

Pengujian menggunakan Grafana k6 dengan beberapa skenario Virtual Users (VU) untuk mengukur waktu respons, keberhasilan request, dan stabilitas aplikasi.

## 3. Lingkungan Pengujian

Aplikasi dijalankan menggunakan Docker Compose dengan dua container utama:

1. Web Application menggunakan PHP 8.4 dan Apache.
2. Database menggunakan PostgreSQL 17.

Aplikasi diakses melalui alamat lokal:

`http://localhost:8080`

## 4. Skenario Pengujian

### 4.1 Pengujian 1 Virtual User

- Virtual Users: 1
- Durasi: 30 detik
- Total checks: 30
- Checks berhasil: 30 (100%)
- Checks gagal: 0
- Rata-rata response time: 13,84 ms
- P95 response time: 23,23 ms
- HTTP request gagal: 0%

### 4.2 Pengujian 25 Virtual Users

- Virtual Users: 25
- Durasi: 60 detik
- Total checks: 1.450
- Checks berhasil: 1.450 (100%)
- Checks gagal: 0
- Rata-rata response time: 47,73 ms
- P95 response time: 13,33 ms
- Maximum response time: 4,18 detik
- HTTP request gagal: 0%
- Throughput: sekitar 23,81 request/detik

## 5. Analisis Hasil

Berdasarkan hasil pengujian, aplikasi berhasil memberikan respons HTTP 200 pada seluruh checks yang dilakukan.

Pengujian dengan 25 Virtual Users menghasilkan 1.450 checks berhasil tanpa kegagalan request.

Nilai P95 sebesar 13,33 ms menunjukkan bahwa 95% request memiliki waktu respons tidak lebih dari nilai tersebut.

Namun, terdapat waktu respons maksimum sebesar 4,18 detik. Hal ini menunjukkan bahwa masih terdapat request tertentu yang membutuhkan waktu lebih lama.

## 6. Kesimpulan

Berdasarkan pengujian menggunakan Grafana k6, aplikasi E-Learning SMK berhasil melewati skenario pengujian lokal dengan 1 dan 25 Virtual Users.

Seluruh checks berhasil dan tidak ditemukan HTTP request yang gagal.

Hasil ini menunjukkan bahwa aplikasi mampu menangani skenario pengujian yang telah dilakukan. Namun, pengujian lanjutan dengan jumlah pengguna lebih besar dan skenario transaksi pembelajaran yang lebih kompleks tetap diperlukan.

Pengujian ini belum dapat dijadikan bukti bahwa sistem mampu menangani seluruh 850 pengguna secara bersamaan.

## 7. Bukti Pengujian

Bukti yang perlu dilampirkan:

1. Screenshot Docker Compose ketika container berstatus healthy.
2. Screenshot hasil pengujian k6 dengan 1 Virtual User.
3. Screenshot hasil pengujian k6 dengan 25 Virtual Users.
4. Screenshot Pull Request yang telah berhasil di-merge.
5. File script pengujian `tests/k6/uji.js`.

## 8. File Pendukung

- `tests/k6/uji.js`
- `docs/hasil-kinerja.md`
- `docs/dokumentasi-pengujian-kinerja.md`
