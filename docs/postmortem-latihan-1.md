# Postmortem Latihan Insiden 1

## 1. Ringkasan Insiden

Terjadi gangguan pada database aplikasi yang menyebabkan aplikasi menghasilkan respons HTTP 5xx. Gangguan berhasil dideteksi melalui alert Grafana yang berubah dari Pending menjadi Firing.

## 2. Dampak

Database tidak tersedia selama simulasi. Aplikasi mengalami error akibat kegagalan koneksi database. Jumlah pengguna dan request yang terdampak belum diukur secara khusus.

**Severity:** SEV-2 (sementara).

## 3. Timeline Insiden

| Waktu (WIB) | Kejadian |
|---|---|
| 21:39:21 | Database dihentikan |
| 21:39:40 | Alert berubah menjadi Pending |
| 21:40:10 | Alert berubah menjadi Firing |
| 21:40:43 | Database dinyalakan kembali |
| 21:41:50 | Alert kembali Normal |

## 4. Akar Penyebab dan Faktor Pendukung

Akar penyebab gangguan adalah database dihentikan sehingga aplikasi tidak dapat melakukan koneksi ke database. Alert Grafana membantu mendeteksi peningkatan error rate 5xx.

## 5. Evaluasi

**Yang berjalan baik:**
- Alert Grafana berhasil mendeteksi gangguan.
- Status alert berubah dari Pending menjadi Firing.
- Database berhasil dipulihkan.
- Alert kembali Normal.

**Yang perlu diperbaiki:**
- Pemantauan kondisi database perlu ditingkatkan.
- Prosedur komunikasi dan pencatatan insiden perlu diperjelas.
- Pengujian pemulihan perlu dilakukan secara berkala.

## 6. Tindak Lanjut

| Tindakan | Penanggung Jawab | Tenggat |
|---|---|---|
| Memeriksa konfigurasi alert Grafana | Irza | 7 hari |
| Mengevaluasi prosedur pemulihan database | Irza | 7 hari |
| Melengkapi dokumentasi insiden | Irza | 3 hari |