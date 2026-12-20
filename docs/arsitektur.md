
# PERANCANGAN ARSITEKTUR SISTEM E-LEARNING SMK

**Kelompok:** 5  
**Nomor Kasus:** 5 – E-Learning SMK  
**Perancang Diagram:** Amelia Surya Anisa  
**NIM:** 24161562037  
---

## 1. Gambaran Umum Sistem

Sistem E-Learning SMK merupakan aplikasi pembelajaran berbasis web yang dirancang untuk mendukung kegiatan belajar mengajar secara daring. Sistem digunakan oleh siswa dan guru untuk mengakses materi pembelajaran, melihat video pembelajaran, mengumpulkan tugas, melaksanakan ujian online, serta melihat hasil pembelajaran.

Berdasarkan analisis kebutuhan kelompok, sistem dirancang untuk melayani sekitar 800 siswa dan 50 guru. Sistem memiliki karakteristik beban kerja berbentuk *spike*, yaitu peningkatan jumlah pengguna secara tiba-tiba ketika ujian online berlangsung. Pada kondisi tersebut, banyak siswa dapat melakukan login dan mengirimkan jawaban ujian secara bersamaan.

Selain itu, sistem harus mampu menyimpan data materi, tugas, nilai, dan jawaban ujian dengan aman. Pertumbuhan penyimpanan video diperkirakan mencapai 2 GB setiap bulan.

Sistem dikelola oleh satu guru TKJ dengan bantuan siswa. Oleh karena itu, arsitektur dirancang agar mudah dikelola, dapat dikembangkan sesuai pertumbuhan pengguna, dan mampu menjaga ketersediaan data pembelajaran.

Perancangan arsitektur ini menggunakan pendekatan C4 Model yang terdiri dari:

1. System Context Diagram (C4 Level 1).
2. Container Diagram (C4 Level 2).

## 2. Tujuan Perancangan

Tujuan perancangan arsitektur sistem E-Learning SMK adalah:

1. Menggambarkan hubungan antara pengguna dengan sistem E-Learning SMK.
2. Menjelaskan komponen utama yang membentuk sistem.
3. Menentukan hubungan komunikasi antara aplikasi, database, dan penyimpanan materi.
4. Mendukung kebutuhan akses banyak pengguna secara bersamaan.
5. Mengantisipasi lonjakan pengguna ketika ujian online berlangsung.
6. Menjaga keamanan dan ketersediaan data pembelajaran, tugas, serta jawaban ujian.
7. Menyediakan rancangan arsitektur yang dapat dikembangkan sesuai kebutuhan sekolah.


## 3. Dokumen Terkait

Perancangan arsitektur ini mengacu pada dokumen kelompok berikut:

- Analisis kebutuhan: [kebutuhan.md](kebutuhan.md)
- Keputusan arsitektur: [keputusan.md](keputusan.md)
- Architecture Decision Records: [Folder ADR](adr/)

Dokumen analisis kebutuhan digunakan sebagai dasar untuk menentukan komponen dan hubungan antarbagian sistem. Keputusan arsitektur dan ADR digunakan untuk mencatat alasan pemilihan teknologi, infrastruktur, serta pendekatan pengembangan sistem.

## 4. D.1 – System Context Diagram (C4 Level 1)

### 4.1 Deskripsi Diagram Context

System Context Diagram merupakan diagram tingkat pertama dalam C4 Model yang menggambarkan hubungan antara sistem E-Learning SMK dengan pihak-pihak yang menggunakan dan mengelolanya.

Diagram ini menunjukkan batas sistem, pengguna utama, serta interaksi antara pengguna dengan aplikasi pembelajaran.

### 4.2 Diagram Context

```mermaid
flowchart LR
    S["SISWA<br/>Pengguna pembelajaran"]
    G["GURU<br/>Pengelola pembelajaran"]
    T["GURU TKJ / PENGELOLA<br/>Pengelola teknis sistem"]

    E["SISTEM E-LEARNING SMK<br/>Aplikasi pembelajaran berbasis web"]

    S -->|"Login, mengakses materi,<br/>menonton video, mengumpulkan tugas<br/>dan mengirim jawaban ujian"| E

    E -->|"Menampilkan materi, video,<br/>informasi tugas, hasil ujian<br/>dan nilai pembelajaran"| S

    G -->|"Mengunggah materi,<br/>mengelola tugas, membuat ujian<br/>dan mengelola pembelajaran"| E

    E -->|"Menampilkan data pengumpulan tugas,<br/>jawaban ujian dan nilai siswa"| G

    T -->|"Mengelola akun,<br/>konfigurasi dan pemeliharaan sistem"| E

    E -->|"Memberikan informasi kondisi<br/>dan status sistem"| T
```

### 4.3 Penjelasan Diagram Context

Berdasarkan diagram di atas, terdapat tiga pihak utama yang berinteraksi dengan sistem E-Learning SMK.

**1. Siswa**

Siswa merupakan pengguna utama sistem E-Learning SMK. Siswa dapat melakukan beberapa aktivitas, yaitu:

- Melakukan login ke sistem.
- Mengakses materi pembelajaran.
- Melihat dan menonton video pembelajaran.
- Mengumpulkan tugas secara online.
- Mengikuti ujian online.
- Mengirimkan jawaban ujian.
- Melihat hasil pembelajaran dan nilai.

**2. Guru**

Guru bertanggung jawab mengelola kegiatan pembelajaran melalui sistem E-Learning SMK. Aktivitas guru meliputi:

- Melakukan login ke sistem.
- Menambahkan dan memperbarui materi pembelajaran.
- Mengunggah video pembelajaran.
- Membuat dan mengelola tugas.
- Membuat dan mengelola ujian online.
- Memeriksa pengumpulan tugas.
- Melihat jawaban dan hasil ujian siswa.
- Memberikan dan mengelola nilai siswa.

**3. Guru TKJ / Pengelola**

Guru TKJ bertugas membantu pengelolaan dan pemeliharaan sistem. Pengelola memiliki tanggung jawab sebagai berikut:

- Mengelola akun dan hak akses pengguna.
- Mengatur konfigurasi aplikasi.
- Memantau kondisi dan kinerja sistem.
- Membantu menangani permasalahan teknis.
- Memastikan aplikasi dapat digunakan oleh siswa dan guru.
- Membantu menjaga keamanan dan ketersediaan sistem.

**Kesimpulan Diagram Context**

Sistem E-Learning SMK menjadi pusat interaksi antara siswa, guru, dan guru TKJ sebagai pengelola. Ketiga pihak tersebut memiliki hak akses dan aktivitas yang berbeda sesuai dengan tanggung jawab masing-masing.

Melalui sistem ini, kegiatan pembelajaran dapat dilakukan secara daring, mulai dari penyampaian materi hingga pelaksanaan ujian dan pengelolaan nilai.

## 5. D.2 – Container Diagram (C4 Level 2)

### 5.1 Deskripsi Container Diagram

Container Diagram merupakan diagram tingkat kedua dalam C4 Model yang menjelaskan komponen utama penyusun sistem E-Learning SMK beserta teknologi dan hubungan komunikasinya.

Pada rancangan ini, sistem dibagi menjadi beberapa komponen utama, yaitu:

1. Web Browser sebagai antarmuka pengguna.
2. Load Balancer sebagai pengatur distribusi permintaan pengguna.
3. Web Application sebagai pemroses fitur pembelajaran.
4. Database PostgreSQL sebagai penyimpanan data terstruktur.
5. Object Storage sebagai rancangan penyimpanan file materi, video, dan tugas.

Rancangan aplikasi mempertahankan teknologi dasar kelompok yang menggunakan PHP 8.4, Apache, Docker, dan PostgreSQL 17. Komponen penyimpanan objek dan distribusi beban merupakan rancangan pengembangan yang perlu diintegrasikan pada implementasi berikutnya.

### 5.2 Komponen Utama Sistem

**1. Web Browser**

Web Browser merupakan antarmuka yang digunakan oleh siswa, guru, dan pengelola untuk mengakses aplikasi E-Learning SMK.

Teknologi yang digunakan:
- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.

Komunikasi dilakukan menggunakan protokol HTTPS agar pertukaran data antara pengguna dan aplikasi terlindungi.

**2. Load Balancer**

Load Balancer merupakan komponen yang bertugas menerima permintaan dari pengguna dan mendistribusikannya ke instance aplikasi yang tersedia.

Fungsi Load Balancer:

- Membagikan permintaan pengguna ke beberapa instance aplikasi.
- Mengurangi risiko penumpukan permintaan pada satu instance.
- Membantu menjaga ketersediaan layanan.
- Mendukung pengembangan kapasitas ketika terjadi lonjakan pengguna saat ujian online.

Komponen ini merupakan bagian dari rancangan target arsitektur dan belum dianggap tersedia pada aplikasi dasar kelompok.

**3. Web Application**

Web Application merupakan komponen utama yang menjalankan proses bisnis sistem E-Learning SMK.

Teknologi dasar yang digunakan:
- PHP 8.4.
- Apache.
- Docker Container.

Fungsi Web Application:

- Memproses autentikasi dan login pengguna.
- Mengelola hak akses siswa, guru, dan pengelola.
- Menampilkan materi pembelajaran.
- Mengelola video pembelajaran.
- Memproses pengumpulan tugas.
- Menjalankan ujian online.
- Menyimpan dan memproses jawaban ujian.
- Menampilkan hasil pembelajaran dan nilai siswa.

Untuk menghadapi lonjakan pengguna, jumlah instance aplikasi direncanakan dapat ditambah sesuai kebutuhan kapasitas.

**4. Database**

Database merupakan komponen yang digunakan untuk menyimpan data terstruktur sistem E-Learning SMK.

Teknologi dasar yang digunakan adalah PostgreSQL 17.

Data yang disimpan meliputi:

- Data pengguna.
- Data siswa dan guru.
- Data mata pelajaran.
- Data materi pembelajaran.
- Data tugas.
- Data ujian.
- Data jawaban ujian.
- Data nilai siswa.

Komunikasi antara Web Application dan Database menggunakan koneksi PostgreSQL melalui jaringan internal. Koneksi antarkomponen pada lingkungan produksi direncanakan menggunakan perlindungan TLS.

Database harus memiliki mekanisme pencadangan agar data pembelajaran dan jawaban ujian dapat dipulihkan ketika terjadi kegagalan.

**5. Object Storage**

Object Storage merupakan komponen penyimpanan file yang direncanakan untuk menyimpan data berukuran besar.

Data yang disimpan meliputi:

- Video pembelajaran.
- File materi pembelajaran.
- Dokumen tugas.
- File pendukung pembelajaran.

Object Storage dipilih sebagai rancangan pengembangan karena pertumbuhan video diperkirakan mencapai 2 GB setiap bulan.

Pemisahan penyimpanan file dari database membantu mengurangi beban penyimpanan file berukuran besar pada database.

Komunikasi antara Web Application dan Object Storage direncanakan menggunakan HTTPS melalui API penyimpanan objek.

Object Storage masih merupakan rancangan target dan belum diklaim sudah terintegrasi pada aplikasi dasar.

### 5.3 Diagram Container

```mermaid
flowchart TB
    S["SISWA"]
    G["GURU"]
    T["GURU TKJ / PENGELOLA"]

    B["WEB BROWSER<br/>Chrome / Firefox / Edge"]

    subgraph CLOUD["BATAS LINGKUNGAN CLOUD E-LEARNING SMK<br/>Provider dan region mengikuti keputusan kelompok"]
        
        LB["LOAD BALANCER<br/>Distribusi permintaan pengguna"]

        subgraph APP["LAPISAN APLIKASI"]
            W["WEB APPLICATION<br/>PHP 8.4 + Apache<br/>Docker Container"]
        end

        subgraph DATA["LAPISAN PENYIMPANAN"]
            DB[("DATABASE<br/>PostgreSQL 17<br/>Data pengguna, materi,<br/>tugas, ujian dan nilai")]

            OS[("OBJECT STORAGE<br/>Video, materi dan<br/>file tugas")]
        end
    end

    S -->|"HTTPS"| B
    G -->|"HTTPS"| B
    T -->|"HTTPS"| B

    B -->|"HTTPS"| LB
    LB -->|"HTTP / HTTPS internal"| W

    W -->|"SQL melalui koneksi PostgreSQL"| DB
    W -->|"HTTPS / API penyimpanan objek"| OS

    classDef actor fill:#E8F0FE,stroke:#315A9A,color:#172554
    classDef application fill:#14265C,stroke:#0B1745,color:#FFFFFF
    classDef database fill:#166534,stroke:#14532D,color:#FFFFFF
    classDef storage fill:#854D0E,stroke:#713F12,color:#FFFFFF
    classDef network fill:#475569,stroke:#334155,color:#FFFFFF

    class S,G,T actor
    class W application
    class DB database
    class OS storage
    class B,LB network
```

### 5.4 Penjelasan Alur Komunikasi Container

Berdasarkan diagram Container di atas, alur komunikasi sistem adalah sebagai berikut:

1. Siswa, guru, dan pengelola membuka aplikasi melalui Web Browser.
2. Web Browser mengirimkan permintaan kepada sistem menggunakan protokol HTTPS.
3. Load Balancer menerima dan mendistribusikan permintaan menuju Web Application.
4. Web Application memproses permintaan sesuai hak akses pengguna.
5. Web Application berkomunikasi dengan Database PostgreSQL untuk mengambil dan menyimpan data terstruktur.
6. Web Application berkomunikasi dengan Object Storage untuk mengakses dan menyimpan file materi, video, dan tugas.
7. Hasil pemrosesan dikirimkan kembali kepada pengguna melalui Web Browser.

### 5.5 Hubungan Antarcontainer

| Komponen sumber | Komponen tujuan | Protokol komunikasi | Fungsi |
|---|---|---|---|
| Web Browser | Load Balancer | HTTPS | Mengirim permintaan pengguna |
| Load Balancer | Web Application | HTTP/HTTPS internal | Mendistribusikan permintaan |
| Web Application | Database | PostgreSQL SQL | Mengelola data terstruktur |
| Web Application | Object Storage | HTTPS / API | Mengelola file pembelajaran |

### 5.6 Batas Provider dan Region

Sistem dirancang untuk ditempatkan pada lingkungan cloud agar dapat dikembangkan sesuai kebutuhan pengguna.

Pemilihan provider dan region harus mengikuti keputusan bersama kelompok pada dokumen `keputusan.md`.

Aspek yang perlu dipertimbangkan:

1. Ketersediaan layanan cloud.
2. Kemampuan meningkatkan kapasitas aplikasi.
3. Ketersediaan layanan database dan penyimpanan objek.
4. Biaya penggunaan infrastruktur.
5. Lokasi penyimpanan dan perlindungan data.
6. Ketersediaan layanan pencadangan.

Nama provider dan region final akan dicantumkan setelah keputusan arsitektur kelompok disepakati.

## 6. Pertimbangan Kualitas Arsitektur

### 6.1 Scalability

Sistem harus mampu menangani peningkatan jumlah pengguna, terutama ketika ujian online berlangsung.

Strategi yang direncanakan:

- Menggunakan Load Balancer untuk mendistribusikan permintaan.
- Menambah instance Web Application ketika beban meningkat.
- Memisahkan penyimpanan file dari database.
- Memantau penggunaan CPU, RAM, dan jaringan.

### 6.2 Availability

Ketersediaan sistem perlu dijaga agar kegiatan pembelajaran tidak mudah terganggu.

Strategi yang direncanakan:

- Menyediakan lebih dari satu instance aplikasi.
- Memantau kondisi layanan.
- Menyediakan mekanisme pencadangan database.
- Menyiapkan prosedur pemulihan ketika terjadi kegagalan.

### 6.3 Security

Keamanan sistem diperlukan untuk melindungi informasi siswa, guru, tugas, dan hasil ujian.

Strategi yang diterapkan atau direncanakan:

- Menggunakan HTTPS untuk komunikasi pengguna.
- Menerapkan autentikasi login.
- Mengatur hak akses berdasarkan peran pengguna.
- Melindungi koneksi database.
- Melakukan pencadangan data secara berkala.
- Menjaga kredensial dan konfigurasi rahasia agar tidak tersimpan di repository publik.

### 6.4 Data Durability

Data jawaban ujian harus tersimpan dengan baik dan tidak boleh hilang ketika terjadi gangguan.

Strategi yang direncanakan:

- Menyimpan jawaban ujian pada database.
- Memberikan konfirmasi setelah jawaban berhasil disimpan.
- Menggunakan mekanisme transaksi database.
- Melakukan pencadangan database secara berkala.
- Menyiapkan prosedur pemulihan data.

## 7. Kesimpulan Perancangan Arsitektur

Berdasarkan hasil perancangan menggunakan C4 Model, sistem E-Learning SMK memiliki tiga aktor utama, yaitu siswa, guru, dan guru TKJ sebagai pengelola.

Pada C4 Level 1, System Context Diagram menggambarkan hubungan dan aktivitas ketiga aktor dengan sistem E-Learning SMK.

Pada C4 Level 2, Container Diagram menjelaskan komponen utama yang membentuk sistem, yaitu Web Browser, Load Balancer, Web Application, Database PostgreSQL, dan Object Storage.

Rancangan ini mempertimbangkan kebutuhan sekitar 800 siswa dan 50 guru, peningkatan beban ketika ujian online, serta pertumbuhan penyimpanan video sekitar 2 GB setiap bulan.

Penggunaan Load Balancer, penambahan instance aplikasi, dan pemisahan penyimpanan file diharapkan dapat membantu pengembangan sistem agar lebih mudah ditingkatkan kapasitasnya.

Dengan demikian, perancangan arsitektur ini menjadi dasar pengembangan sistem E-Learning SMK yang terstruktur, mudah dikembangkan, dan mampu mendukung kegiatan pembelajaran daring.

## 8. Catatan Pengembangan dan Validasi

Dokumen ini merupakan rancangan arsitektur target berdasarkan kebutuhan kelompok dan teknologi aplikasi dasar.

Beberapa komponen masih memerlukan keputusan dan validasi sebelum implementasi, yaitu:

1. Provider dan region cloud harus ditetapkan bersama kelompok.
2. Load Balancer harus dikonfigurasi dan diuji.
3. Penambahan instance aplikasi harus disesuaikan dengan hasil pengujian beban.
4. Object Storage harus dipilih dan diintegrasikan.
5. Database harus memiliki mekanisme backup dan pemulihan.
6. Keamanan komunikasi dan pengiriman jawaban ujian harus diuji.

Dokumen arsitektur dapat diperbarui pada tahapan berikutnya sesuai hasil keputusan kelompok dan evaluasi implementasi.

---
