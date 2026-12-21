## Hasil Pengujian D.2

Berdasarkan latihan gangguan database, Grafana berhasil mendeteksi peningkatan error rate dan mengubah status alert secara berurutan:

| Status | Waktu |
|---|---|
| Pending | 17:48:30 WIB |
| Firing | 17:49:00 WIB |
| Normal | 17:52:50 WIB |

Konfigurasi alert menggunakan evaluation interval 10 detik dan pending period 30 detik. Alert kembali Normal setelah layanan database dipulihkan dan error rate kembali berada di bawah ambang batas 5%.