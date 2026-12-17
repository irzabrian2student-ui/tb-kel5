
# E-Learning SMK · Kelompok 5 (Kasus No. 5)

Sistem E-Learning SMK merupakan sistem pembelajaran berbasis web untuk mendukung kegiatan belajar mengajar secara daring. Sistem ini dirancang untuk membantu siswa dan guru dalam mengakses materi, video pembelajaran, mengumpulkan tugas, dan melaksanakan ujian online.

## Anggota Kelompok

| NIM | Nama | Peran |
|---|---|---|
| 24161562020 | Mia Mei Luviani | Analis kebutuhan |
| 24161562042 | Muhamad Wildan Prakoso | Analis solusi & biaya |
| 24161562037 | Amelia Surya Anisa| Perancang diagram |
| 24161562040 | Irza Brian Prayoga | Penulis ADR / Koordinator |

## Aplikasi Dasar

Aplikasi dasar menggunakan aplikasi Buku Tamu dari repository `cc-24161562037-app` milik anggota kelompok. Aplikasi tersebut dipilih karena telah memiliki konfigurasi Docker Compose dan manifest Kubernetes dari praktikum sebelumnya sehingga dapat digunakan sebagai dasar pengembangan arsitektur cloud.

## Cara Menjalankan

### Docker Compose (P7)

```bash
docker compose up -d --build
```

Akses aplikasi melalui:

`http://localhost:8080`

### Kubernetes (P8)

Manifest Kubernetes tersedia di:

`k8s/app.yaml`

## Dokumen Desain

- [Analisis Kebutuhan](docs/kebutuhan.md)
- [Keputusan Arsitektur](docs/keputusan.md)
- [Diagram Arsitektur](docs/arsitektur.md)
- [Architecture Decision Records](docs/adr/)

Tes deployment otomatis Blitz
