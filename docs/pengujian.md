# Pengujian Fungsional

## D.1 Tabel 1 – Kebutuhan dan Kriteria Lulus

Tabel berikut disusun berdasarkan dokumen **docs/kebutuhan.md** pada Praktikum P09.

| Kebutuhan | Skenario Uji | Kriteria Lulus |
|------------|--------------|----------------|
| Sistem menyediakan fitur login untuk siswa dan guru | Login menggunakan akun valid dan akun tidak valid | Login berhasil untuk akun valid dan ditolak untuk akun tidak valid |
| Guru dapat menambahkan, mengubah, dan menghapus materi pembelajaran | Tambah, ubah, dan hapus materi | Seluruh operasi berhasil tanpa error |
| Siswa dapat melihat materi dan video pembelajaran | Membuka halaman materi dan video | Materi berhasil ditampilkan |
| Siswa dapat mengumpulkan tugas | Upload tugas | Tugas berhasil tersimpan |
| Guru dapat membuat dan mengelola ujian online | Membuat dan mengubah ujian | Data ujian berhasil disimpan |
| Siswa dapat mengerjakan ujian dan mengirim jawaban | Submit jawaban | Jawaban berhasil disimpan dan muncul konfirmasi |
| Sistem menyimpan jawaban ujian dan memberikan konfirmasi | Mengirim jawaban ujian | Jawaban tersimpan tanpa kehilangan data |
| Guru dapat melihat hasil tugas dan nilai siswa | Membuka halaman nilai | Data berhasil ditampilkan |
| Sistem mampu melayani 100 pengguna bersamaan | Load Test 25 → 50 → 100 VU | p95 < 2 detik |
| Error aplikasi rendah saat beban tinggi | Load Test | Error rate < 1% |
| Aplikasi selalu tersedia | Monitoring endpoint `/health` | Uptime ≥ 99,9% |
| Aplikasi dapat pulih ketika database terganggu | Menghentikan database sementara lalu menjalankannya kembali | Recovery < 5 menit |

---

# D.2 Test Case Pengujian

Pengujian dilakukan menggunakan perintah curl terhadap aplikasi.

## Perintah Pengujian

```bash
URL=https://tb-kel5.onrender.com

curl -i $URL/health

curl -s -o /dev/null -w "%{http_code}\n" $URL/

curl -s -o /dev/null -w "%{http_code}\n" -d "nama=Ani" $URL/tamu

curl -s -o /dev/null -w "%{http_code}\n" -d "nama=" $URL/tamu

curl -s -o /dev/null -w "%{http_code}\n" -d "nama[]=x" $URL/tamu

curl -s -o /dev/null -w "%{http_code}\n" $URL/tidak-ada
```

> Ganti URL di atas sesuai alamat Render kelompok.

## Tabel 2 – Hasil Pengujian

| ID | Langkah Pengujian | Hasil yang Diharapkan | Hasil Aktual | Status |
|----|-------------------|-----------------------|--------------|--------|
| F-01 | Membuka halaman utama | HTTP 200 | Diisi setelah pengujian | - |
| F-02 | Menambahkan nama "Ani" | HTTP 302 dan data tampil | Diisi setelah pengujian | - |
| F-03 | Mengirim nama kosong | HTTP 400 | Diisi setelah pengujian | - |
| F-04 | Mengirim `nama[]=x` | HTTP 400 | Diisi setelah pengujian | - |
| F-05 | Membuka halaman yang tidak ada | HTTP 404 | Diisi setelah pengujian | - |
| F-06 | Mengakses `/health` | HTTP 200 | Diisi setelah pengujian | - |
| F-07 | Mengakses `/health` ketika database dimatikan | HTTP 503 | Diisi setelah pengujian | - |

---

# D.3 Temuan F-04 dan Perbaikannya

## Permasalahan

Pada saat dilakukan pengujian menggunakan parameter

```text
nama[]=x
```

aplikasi menghasilkan HTTP 500 Internal Server Error.

## Penyebab

Variabel `$_POST["nama"]` diasumsikan selalu berupa string.

Ketika data dikirim menggunakan

```text
nama[]=x
```

PHP mengubah nilai tersebut menjadi array sehingga fungsi

```php
trim($_POST["nama"])
```

menghasilkan TypeError.

## Kode Sebelum Perbaikan

```php
$nama = trim($_POST["nama"] ?? "");
```

## Kode Sesudah Perbaikan

```php
$nama = $_POST["nama"] ?? "";
$nama = is_string($nama) ? trim($nama) : "";
```

## Hasil Setelah Perbaikan

| Input | Hasil |
|--------|-------|
| nama=Budi | HTTP 302 |
| nama= | HTTP 400 |
| nama[]=x | HTTP 400 |

Dengan perubahan tersebut aplikasi berhasil menolak input yang tidak valid dan tidak lagi menghasilkan HTTP 500.

---

# F.3 Reliability

## Tujuan

Memastikan aplikasi tetap berjalan dengan baik setelah dilakukan perbaikan bug.

## Langkah Pengujian

1. Menjalankan aplikasi menggunakan Docker Compose.
2. Mengakses endpoint `/health`.
3. Menambahkan beberapa data tamu.
4. Mengirim input kosong.
5. Mengirim input berupa array.
6. Mengakses halaman utama secara berulang.

## Hasil

Seluruh fungsi utama aplikasi dapat dijalankan tanpa mengalami crash setelah perbaikan bug F-04 diterapkan.

Endpoint `/health` memberikan status sesuai kondisi database.

Input tidak valid ditolak dengan HTTP 400.

## Kesimpulan

Setelah dilakukan perbaikan pada validasi input, aplikasi menjadi lebih stabil dan mampu menangani input yang tidak sesuai tanpa menyebabkan server error.