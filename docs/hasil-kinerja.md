\# Hasil Pengujian Kinerja Aplikasi



\## 1. Lingkungan Pengujian



Pengujian kinerja dilakukan menggunakan Grafana k6 versi 1.8.2 dengan aplikasi yang berjalan menggunakan Docker Compose.



| Komponen | Konfigurasi |

|---|---|

| Aplikasi | PHP 8.4 Apache |

| Database | PostgreSQL 17 |

| Container | Docker Compose |

| Load Testing | Grafana k6 1.8.2 |

| Virtual Users | 25 VU |

| Durasi | 60 detik |



\## 2. Hasil Pengujian



| Parameter | Hasil |

|---|---:|

| Total HTTP Requests | 1.450 |

| Checks Succeeded | 100% |

| Checks Failed | 0% |

| Average Response Time | 47,73 ms |

| Minimum Response Time | 7,67 ms |

| Median Response Time | 10,67 ms |

| P90 | 12,56 ms |

| P95 | 13,33 ms |

| Maximum Response Time | 4,18 detik |

| HTTP Request Failed | 0% |

| Throughput | 23,81 request/detik |



\## 3. Evaluasi Threshold



| Kriteria | Target | Hasil | Status |

|---|---|---|---|

| P95 Response Time | < 1.000 ms | 13,33 ms | LULUS |

| HTTP Request Failed | < 1% | 0% | LULUS |

| HTTP Status | 200 | Berhasil | LULUS |



\## 4. Analisis



Berdasarkan hasil pengujian, aplikasi berhasil menangani beban 25 Virtual Users selama 60 detik dengan total 1.450 HTTP requests.



Nilai P95 sebesar 13,33 ms menunjukkan bahwa sebagian besar permintaan memperoleh respons dengan cepat. Tingkat kegagalan HTTP sebesar 0% menunjukkan seluruh permintaan berhasil pada skenario pengujian ini.



Namun, terdapat waktu respons maksimum sebesar 4,18 detik. Hal ini perlu diperhatikan untuk evaluasi lebih lanjut.



\## 5. Kesimpulan



Pengujian kinerja menunjukkan bahwa aplikasi memenuhi seluruh threshold yang telah ditentukan pada skenario 25 Virtual Users selama 60 detik.



Pengujian ini merupakan pengujian awal dan belum dapat digunakan untuk menyimpulkan kapasitas maksimum aplikasi dalam kondisi produksi.



