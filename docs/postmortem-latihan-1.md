# Postmortem Latihan Insiden 1

## 1. Ringkasan Insiden

Terjadi gangguan pada database aplikasi yang menyebabkan aplikasi menghasilkan respons HTTP 5xx. Gangguan berhasil dideteksi melalui alert Grafana yang berubah dari Pending menjadi Firing.

## 2. Dampak

Database tidak tersedia selama simulasi. Aplikasi mengalami error akibat kegagalan koneksi database. Jumlah pengguna dan request yang terdampak belum diukur secara khusus.

**Severity:** SEV-2 (sementara).

## 3. Timeline Insiden

| Waktu (WIB) | Kejadian |
|---|---|
| 17:47:53 | Database dihentikan |
| 17:48:30 | Alert berubah menjadi Pending |
| 17:49:00 | Alert berubah menjadi Firing |
| 17:49:00 | Severity ditetapkan SEV-2 sementara |
| 17:52:21 | Database dinyalakan kembali |
| 17:52:50 | Alert kembali Normal |

**Durasi insiden:**
- Waktu deteksi (hingga Pending): 37 detik.
- Waktu hingga Firing: 1 menit 7 detik.
- Durasi database tidak tersedia: 4 menit 28 detik.
- Waktu hingga alert Normal: 4 menit 57 detik sejak gangguan dimulai.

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