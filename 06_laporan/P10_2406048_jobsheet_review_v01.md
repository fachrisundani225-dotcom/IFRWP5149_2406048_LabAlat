# Laporan Praktikum Pertemuan 10: Deployment Diagram

| | |
|---|---|
| Mata kuliah | Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149) |
| Program studi | S1 Teknik Informatika, Institut Teknologi Garut |
| Nama | (isi nama) |
| NIM | 2406048 |
| Topik | Deployment diagram: dari komponen ke lingkungan implementasi |
| Studi kasus dan tugas | LAB (Peminjaman dan Pengembalian Peralatan Laboratorium Kampus) dan SIA (Sistem Informasi Akademik) |

---

## 1. Tujuan Praktikum

Setelah praktikum ini, mahasiswa mampu:
1. Menentukan node dan execution environment dari peran pemakai dan penyedia interface pada component diagram Pertemuan 9, tanpa mengarang infrastruktur yang tidak ditetapkan dokumen.
2. Menentukan artifact yang memanifestasikan setiap komponen Pertemuan 9 (manifestation satu berbanding satu, nama tanpa ekstensi berkas karangan).
3. Menempatkan setiap artifact pada node dengan deployment relation beralasan tertulis.
4. Menggambar communication path antar node mengikuti arah dependensi komponen, dengan label generik tanpa nama protokol karangan.
5. Menjelaskan mengapa node dan artifact basis data adalah contoh keputusan desain yang tidak wajib digambar.
6. Menggambar deployment diagram SIA dan merevisi diagram LAB berdasarkan checklist.

## 2. Dasar Teori Singkat

Deployment diagram menunjukkan lingkungan implementasi: node sebagai sumber daya komputasi, artifact sebagai berkas hasil implementasi yang ditempatkan pada node, manifestation artifact ke komponen yang diwujudkannya, deployment relation artifact ke node, dan communication path antar node. Diagram ini menempatkan komponen Pertemuan 9 pada lingkungan implementasi tanpa mendefinisikan ulang komponen.

| Unsur | Bentuk | Pemakaian |
|---|---|---|
| Node | Kubus tiga dimensi | Perangkat Pengguna, Server Aplikasi, (Server Basis Data pada LAB) |
| Device | Node berstereotype `<<device>>` | Perangkat Pengguna |
| Execution environment | Kotak `<<executionEnvironment>>` di dalam node | Lingkungan Eksekusi Aplikasi |
| Artifact | Kotak berlipat `<<artifact>>` | Hasil implementasi tiap komponen |
| Manifestation | Panah putus-putus `<<manifest>>` | Artifact ke komponen P9 |
| Deployment relation | Panah putus-putus `<<deploy>>` | Artifact ke node penampung |
| Communication path | Garis antar node | Label generik "jalur komunikasi" |

Semua nama node dan artifact adalah keputusan desain, karena dokumen tidak menetapkan infrastruktur, nama server, protokol, atau berkas implementasi.

---

## 3. Studi Kasus LAB

### 3.1 Bahan acuan
Component diagram LAB Pertemuan 9 (`P09_2406048_LAB_component_v01`), class diagram dan package LabAlat (P8). Komponen dan interface tidak diubah; yang ditambahkan hanya node, artifact, dan penempatannya.

### 3.2 Tahap 1: node dan execution environment
Tiga node contoh digambar berjajar dari kiri ke kanan sebagai kubus: Perangkat Pengguna (`<<device>>`), Server Aplikasi, dan Server Basis Data. Execution environment `<<executionEnvironment>>` Lingkungan Eksekusi Aplikasi digambar di dalam Server Aplikasi. Urutan node mengikuti arah dependensi komponen P9: pemakai di kiri, penyedia layanan di tengah, contoh penyimpanan di kanan.

### 3.3 Tahap 2: artifact dan manifestation
Artifact Antarmuka Peminjaman digambar di dalam Perangkat Pengguna; Layanan Peminjaman dan Layanan Peralatan di dalam Lingkungan Eksekusi Aplikasi; Basis Data LabAlat di dalam Server Basis Data dengan penanda "contoh keputusan desain". Kotak komponen P9 digambar di bawah tiga artifact pertama dan dihubungkan dengan panah `<<manifest>>`.

### 3.4 Tahap 3 dan final: deployment relation dan communication path

![Deployment diagram LAB final](LAB/P10_2406048_LAB_deployment_v01.png)

*Gambar 1. Deployment diagram LAB final (`LAB/P10_2406048_LAB_deployment_v01.drawio`).*

### 3.5 Pemetaan komponen ke artifact dan node

| Komponen P9 | Artifact | Node penampung | Alasan |
|---|---|---|---|
| Antarmuka Peminjaman | Antarmuka Peminjaman | Perangkat Pengguna (`<<device>>`) | Titik masuk pemakai pada sequence P7, sehingga artifact-nya ditempatkan pada perangkat pemakai. Nama perangkat adalah keputusan desain. |
| Pengelola Peminjaman | Layanan Peminjaman | Server Aplikasi, dalam Lingkungan Eksekusi Aplikasi | Menyediakan Layanan Peminjaman untuk antarmuka, sehingga dijalankan pada node penyedia layanan. |
| Pengelola Peralatan | Layanan Peralatan | Server Aplikasi, dalam Lingkungan Eksekusi Aplikasi | Menyediakan Layanan Peralatan untuk Pengelola Peminjaman; keduanya pada server aplikasi yang sama pada contoh ini. |
| Tidak ada komponen | Basis Data LabAlat | Server Basis Data (contoh keputusan desain) | Dokumen tidak menetapkan penyimpanan persisten; artifact ini tidak memanifestasikan komponen P9 dan tidak wajib digambar. |

### 3.6 Communication path

| Jalur | Alasan |
|---|---|
| Perangkat Pengguna — Server Aplikasi | Antarmuka Peminjaman bergantung pada Layanan Peminjaman, sehingga perangkat pemakai harus dapat bertukar pesan dengan server aplikasi. Label generik: protokol tidak ditetapkan dokumen. |
| Server Aplikasi — Server Basis Data | Hanya ada karena node basis data digambar sebagai contoh keputusan desain. |

### 3.7 Pemeriksaan checklist (LAB)

| Butir | Status |
|---|---|
| Setiap artifact tertelusur ke komponen P9 dengan `<<manifest>>` (kecuali artifact basis data contoh) | Ya (3 manifestation) |
| Setiap artifact ditempatkan pada node dengan `<<deploy>>` beralasan | Ya (4 deployment relation) |
| Node, device, execution environment dengan notasi benar, nama ditandai keputusan desain | Ya |
| Nama artifact tanpa ekstensi/produk karangan | Ya |
| Communication path pemakai ke penyedia, label generik | Ya (2 jalur) |
| Node/artifact basis data ditandai contoh keputusan desain | Ya |
| Bukti Pengajuan dan Laporan Peminjaman bukan artifact | Ya |
| Nama berkas dan folder sesuai pola P10, PNG menyertai .drawio | Ya |

---

## 4. Tugas SIA

### 4.1 Sumber
Component diagram SIA Pertemuan 9 (`P09_2406048_SIA_component_v01`): komponen Antarmuka Hasil Studi, Pengelola Nilai, dan Pengelola Mahasiswa; interface Layanan Nilai dan Layanan Mahasiswa. Komponen tidak diubah.

### 4.2 Hasil

![Deployment diagram SIA final](SIA/P10_2406048_SIA_deployment_v01.png)

*Gambar 2. Deployment diagram SIA final (`SIA/P10_2406048_SIA_deployment_v01.drawio`).*

### 4.3 Node dan alasan penamaan (keputusan desain)

| Node | Alasan |
|---|---|
| Perangkat Pengguna (`<<device>>`) | Antarmuka Hasil Studi hanya membutuhkan Layanan Nilai (pemakai interface) dan menjadi titik masuk Dosen, Admin Akademik, dan Mahasiswa pada sequence P7. |
| Server Aplikasi | Pengelola Nilai dan Pengelola Mahasiswa menyediakan interface, sehingga dijalankan pada node penyedia layanan. |
| Lingkungan Eksekusi Aplikasi (`<<executionEnvironment>>`) | Lingkungan perangkat lunak di dalam Server Aplikasi, ditulis generik tanpa nama produk. |

### 4.4 Artifact, manifestation, dan penempatan

| Artifact | Memanifestasikan | Node penampung | Alasan nama dan penempatan |
|---|---|---|---|
| Antarmuka Hasil Studi | Antarmuka Hasil Studi | Perangkat Pengguna | Dinamai sesuai komponennya; ditempatkan pada perangkat pemakai karena komponen hanya pemakai interface. |
| Layanan Nilai | Pengelola Nilai | Server Aplikasi (dalam Lingkungan Eksekusi Aplikasi) | Dinamai dari interface yang disediakan komponennya; dijalankan pada node penyedia. |
| Layanan Mahasiswa | Pengelola Mahasiswa | Server Aplikasi (dalam Lingkungan Eksekusi Aplikasi) | Dinamai dari interface yang disediakan komponennya; satu server dengan Pengelola Nilai karena keduanya package Akademik. |

### 4.5 Communication path

| Jalur | Alasan |
|---|---|
| Perangkat Pengguna — Server Aplikasi, "jalur komunikasi" | Antarmuka Hasil Studi bergantung pada Pengelola Nilai (P9), sehingga perangkat pemakai harus dapat bertukar pesan dengan server aplikasi. Label generik. |

Dependency Pengelola Nilai → Pengelola Mahasiswa terjadi di dalam Server Aplikasi yang sama, sehingga tidak memerlukan communication path antar node.

### 4.6 Keputusan: node basis data tidak digambar
Dokumen P7, P8, dan P9 tidak menetapkan penyimpanan persisten. Node basis data hanya contoh keputusan desain dan tidak wajib; ketiadaannya tidak mengurangi nilai bila alasan tertulisnya konsisten. Karena itu node, artifact, dan jalur komunikasi basis data tidak digambar pada SIA.

### 4.7 Catatan wajib
- KHS bukan artifact: KHS adalah dokumen keluaran hasil baca atas data Mahasiswa dan Nilai Mata Kuliah.
- Kalender Akademik tetap keputusan terbuka, tidak digambar sebagai artifact atau node.
- Tidak ada nama server, protokol, atau produk basis data yang ditulis seolah-olah ditetapkan dokumen.

### 4.8 Pemeriksaan checklist (SIA)

| Butir | Status |
|---|---|
| Setiap artifact tertelusur ke komponen P9 dengan `<<manifest>>` | Ya (3 artifact, 3 manifestation) |
| Setiap artifact ditempatkan pada node dengan `<<deploy>>` beralasan | Ya (3 deployment relation, 4.4) |
| Node, device, execution environment dengan notasi benar, nama ditandai keputusan desain | Ya |
| Nama artifact tanpa ekstensi/produk karangan | Ya |
| Communication path pemakai ke penyedia, label generik | Ya (1 jalur) |
| Topologi konsisten dengan komponen P9 sendiri, bukan salinan contoh | Ya |
| Node/artifact basis data ditandai contoh bila digambar | Tidak digambar; alasan konsisten (4.6) |
| KHS bukan artifact, Kalender Akademik bukan artifact/node | Ya |
| Nama berkas dan folder sesuai pola P10, PNG menyertai .drawio | Ya |

---

## 5. Logbook

| Keputusan | Alasan |
|---|---|
| Nama node (LAB dan SIA) | Keputusan desain; dokumen tidak menetapkan nama server atau perangkat (3.5, 4.3). |
| Nama artifact | Keputusan desain, mengikuti nama komponen atau interface P9 (3.5, 4.4). |
| LAB: node basis data digambar | Mengikuti contoh jobsheet, ditandai contoh keputusan desain (3.5). |
| SIA: node basis data tidak digambar | Dokumen tidak menetapkan penyimpanan persisten; tidak wajib (4.6). |
| SIA: satu communication path | Dependency antar komponen lain berada pada server yang sama (4.5). |

**Catatan revisi mandiri:** (isi sendiri setelah membuka dan merapikan diagram di draw.io)

---

## 6. Kesimpulan

Deployment diagram LAB menempatkan empat artifact pada tiga node dengan dua jalur komunikasi, sedangkan SIA menempatkan tiga artifact pada dua node dengan satu jalur komunikasi. Setiap artifact (selain artifact basis data contoh LAB) memanifestasikan tepat satu komponen Pertemuan 9, setiap penempatan beralasan tertulis, dan semua nama node dan artifact ditandai sebagai keputusan desain karena dokumen tidak menetapkan infrastruktur.

## 7. Berkas Hasil

```
04_model_analisis/P10/
  LAB/P10_2406048_LAB_deployment_v01.drawio  dan .png
  SIA/P10_2406048_SIA_deployment_v01.drawio  dan .png
```

## 8. Referensi
- Object Management Group. (2017). *OMG Unified Modeling Language, Version 2.5.1*.
- Jobsheet Praktikum Pertemuan 10, 9, dan 8, IFRWP5149, Institut Teknologi Garut.
