# Laporan Praktikum Pertemuan 9: Component Diagram

| | |
|---|---|
| Mata kuliah | Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149) |
| Program studi | S1 Teknik Informatika, Institut Teknologi Garut |
| Nama | (isi nama) |
| NIM | 2406048 |
| Topik | Component diagram: dari class dan package ke komponen perangkat lunak |
| Studi kasus dan tugas | LAB (Peminjaman dan Pengembalian Peralatan Laboratorium Kampus) dan SIA (Sistem Informasi Akademik) |

---

## 1. Tujuan Praktikum

Setelah praktikum ini, mahasiswa mampu:
1. Menentukan komponen dari package dan class diagram Pertemuan 8 serta objek antarmuka sequence Pertemuan 7, tanpa mengarang fungsi baru.
2. Menulis setiap komponen dengan stereotype `<<component>>`, nama, ikon, dan isi class atau sumber dokumennya.
3. Menentukan provided dan required interface dengan operasi yang sama persis dengan nama method class Pertemuan 8.
4. Menghubungkan required interface ke provided interface dengan assembly connector dan menggambar port pada batas komponen.
5. Menentukan dependensi antar komponen dari pemakai ke penyedia beserta alasan tertulisnya.
6. Menggambar component diagram SIA dan merevisi diagram LAB berdasarkan checklist.

## 2. Dasar Teori Singkat

Component diagram menunjukkan bagian perangkat lunak sebagai komponen, layanan yang disediakan dan dibutuhkan lewat interface, serta dependensi antar komponen. Diagram ini digambar untuk satu sistem, bukan satu use case, dan tidak menyalin class diagram apa adanya: class yang tanggung jawabnya satu kesatuan dikelompokkan menjadi satu komponen.

Notasi mengikuti OMG UML 2.5.1:

| Unsur | Bentuk | Pemakaian pada laporan ini |
|---|---|---|
| Component | Kotak `<<component>>` dengan ikon komponen | Setiap komponen |
| Provided interface | Bola (lingkaran kecil) | Sisi komponen penyedia |
| Required interface | Soket (setengah lingkaran) | Sisi komponen pemakai |
| Assembly connector | Garis soket ke bola | Menghubungkan pasangan interface |
| Port | Kotak kecil pada batas komponen | Titik interaksi interface pada komponen penyedia utama |
| Dependency | Panah putus-putus `<<dependency>>` | Dari pemakai ke penyedia |

Dokumen keluaran (Bukti Pengajuan, Laporan Peminjaman, KHS) bukan komponen. Artifact, manifestation, dan delegation connector tidak digambar pada pertemuan ini.

---

## 3. Studi Kasus LAB

### 3.1 Bahan acuan
Class diagram dan package LabAlat (Pertemuan 8), objek antarmuka `:Sistem Peminjaman` pada sequence (Pertemuan 7), dan tabel skenario (Pertemuan 5). Tidak ada komponen keempat pada bahan itu.

### 3.2 Tahap 1: tiga komponen
Tiga kotak komponen digambar berjajar dari kiri ke kanan: Antarmuka Peminjaman, Pengelola Peminjaman, dan Pengelola Peralatan. Setiap kotak memuat stereotype `<<component>>`, nama, ikon komponen di kanan atas, dan isi atau sumbernya (objek antarmuka `:Sistem Peminjaman`; class Peminjaman dan Pengembalian; class Peralatan; package LabAlat pada dua komponen pengelola).

### 3.3 Tahap 2: provided dan required interface
- **Layanan Peminjaman**: `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`
- **Layanan Peralatan**: `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()`

Setiap komponen mencantumkan interface yang disediakan dan yang dibutuhkan pada isinya.

### 3.4 Tahap 3 dan final: assembly connector, port, dan dependency

![Component diagram LAB final](LAB/P09_2406048_LAB_component_v01.png)

*Gambar 1. Component diagram LAB final (`LAB/P09_2406048_LAB_component_v01.drawio`).*

### 3.5 Pemetaan komponen dan alasan pengelompokan

| Komponen | Sumber dokumen | Isi dan interface | Alasan |
|---|---|---|---|
| Antarmuka Peminjaman | Objek antarmuka `:Sistem Peminjaman`, sequence P7 | Tidak memuat class domain; membutuhkan Layanan Peminjaman | Antarmuka adalah titik masuk pemakai pada sequence, sehingga menjadi komponen tersendiri yang hanya membutuhkan layanan. |
| Pengelola Peminjaman | Class Peminjaman dan Pengembalian, package LabAlat, P8 | Menyediakan Layanan Peminjaman; membutuhkan Layanan Peralatan | Pengembalian adalah kejadian atas satu peminjaman dan terikat composition pada Peminjaman, sehingga keduanya satu kesatuan tanggung jawab. |
| Pengelola Peralatan | Class Peralatan, package LabAlat, P8 | Menyediakan Layanan Peralatan | Peralatan ada mandiri di luar peminjaman dan dikelola tersendiri, sehingga menjadi penyedia yang tidak bergantung pada komponen peminjaman. |

### 3.6 Dependency dan alasan arah

| Dependency | Alasan |
|---|---|
| Antarmuka Peminjaman → Pengelola Peminjaman | Antarmuka membutuhkan Layanan Peminjaman; Pengelola Peminjaman menyediakannya. |
| Pengelola Peminjaman → Pengelola Peralatan | Pengelola Peminjaman membutuhkan Layanan Peralatan; Pengelola Peralatan tidak bergantung balik. |

Port digambar pada batas kiri Pengelola Peminjaman, dilalui garis Layanan Peminjaman.

### 3.7 Pemeriksaan checklist (LAB)

| Butir | Status |
|---|---|
| Komponen tertelusur ke P8/P7, tanpa fungsi baru | Ya |
| Stereotype, nama, ikon, isi/sumber pada setiap komponen | Ya |
| Pengelompokan class beralasan tertulis | Ya (3.5) |
| Bola = provided, soket = required, nama sama persis | Ya |
| Operasi interface sama persis dengan method P8 | Ya |
| Setiap soket terhubung ke bola | Ya (2 pasangan) |
| Dependency putus-putus dari pemakai ke penyedia, beralasan | Ya (3.6) |
| Port pada batas penyedia utama | Ya (Pengelola Peminjaman) |
| Bukti Pengajuan, Laporan Peminjaman bukan komponen | Ya |
| Tanpa artifact, manifestation, delegation connector | Ya |
| Nama berkas dan folder sesuai pola P09, PNG menyertai .drawio | Ya |

---

## 4. Tugas SIA

### 4.1 Sumber
Package Akademik dan class Mahasiswa serta Nilai Mata Kuliah (`P08_2406048_SIA_class_v01.drawio`), dan objek antarmuka `:Sistem Hasil Studi` (`P07_2406048_SIA_sequence_v01.drawio`). Fakta dari berkas tersebut:
- Class Mahasiswa: `tambah()`, `ubah()`, `hapus()`.
- Class Nilai Mata Kuliah: `inputNilai(nilai: int)`, `publikasikan()`.
- Asosiasi "nilai milik mahasiswa": Nilai Mata Kuliah 0..* ke Mahasiswa 1.
- Pada sequence, `:Sistem Hasil Studi` memanggil `inputNilai()` dan `publikasikan()` pada `:Nilai Mata Kuliah`.

### 4.2 Hasil

![Component diagram SIA final](SIA/P09_2406048_SIA_component_v01.png)

*Gambar 2. Component diagram SIA final (`SIA/P09_2406048_SIA_component_v01.drawio`).*

### 4.3 Komponen dan alasan pengelompokan

| Komponen | Sumber | Alasan |
|---|---|---|
| Antarmuka Hasil Studi | Objek antarmuka `:Sistem Hasil Studi`, sequence P7 | Titik masuk Dosen, Admin Akademik, dan Mahasiswa pada sequence. Tidak memuat class domain, hanya membutuhkan layanan. |
| Pengelola Nilai | Class Nilai Mata Kuliah, package Akademik, P8 | Memegang tanggung jawab penyimpanan nilai dan status publikasi. Kedua methodnya dipanggil dari `:Sistem Hasil Studi` pada sequence. |
| Pengelola Mahasiswa | Class Mahasiswa, package Akademik, P8 | Memegang pengelolaan data mahasiswa. Ada mandiri, sementara Nilai Mata Kuliah bergantung padanya (asosiasi 0..* ke 1), sehingga keduanya dipisah. |

### 4.4 Interface dan alasan nama

| Interface | Operasi | Penyedia → Pemakai | Alasan nama |
|---|---|---|---|
| Layanan Nilai | `inputNilai(nilai: int)`, `publikasikan()` | Pengelola Nilai → Antarmuka Hasil Studi | Menamai layanan class Nilai Mata Kuliah, mengikuti pola "Layanan ..." pada contoh LAB. |
| Layanan Mahasiswa | `tambah()`, `ubah()`, `hapus()` | Pengelola Mahasiswa → Pengelola Nilai | Menamai layanan pengelolaan data class Mahasiswa. |

### 4.5 Dependency dan alasan arah

| Dependency | Alasan |
|---|---|
| Antarmuka Hasil Studi → Pengelola Nilai | Pada sequence P7, `:Sistem Hasil Studi` memanggil `inputNilai()` dan `publikasikan()` pada `:Nilai Mata Kuliah`. |
| Pengelola Nilai → Pengelola Mahasiswa | Class diagram P8: setiap nilai milik satu mahasiswa (0..* ke 1), sehingga Pengelola Nilai membutuhkan Layanan Mahasiswa. |

Catatan: dependency kedua tertelusur ke asosiasi class P8, bukan ke pesan pada sequence P7 (sequence tidak menampilkan pemanggilan method Mahasiswa). Port digambar pada batas kiri Pengelola Nilai, penyedia utama.

### 4.6 Catatan wajib
- KHS bukan komponen: KHS adalah dokumen keluaran hasil baca atas data Mahasiswa dan Nilai Mata Kuliah.
- Kalender Akademik tetap keputusan terbuka dan tidak digambar sebagai komponen.
- Rincian atribut Mahasiswa tidak dikarang pada diagram ini.
- Artifact, manifestation, dan delegation connector tidak digambar.

### 4.7 Pemeriksaan checklist (SIA)

| Butir | Status |
|---|---|
| Komponen tertelusur ke P8/P7, tanpa fungsi baru | Ya |
| Stereotype, nama, ikon, isi/sumber pada setiap komponen | Ya |
| Pengelompokan class beralasan tertulis | Ya (4.3) |
| Bola = provided, soket = required, nama sama persis | Ya |
| Operasi interface sama persis, termasuk `inputNilai(nilai: int)` | Ya |
| Setiap soket terhubung ke bola | Ya (2 pasangan) |
| Dependency putus-putus dari pemakai ke penyedia, beralasan | Ya (4.5) |
| Port pada batas penyedia utama | Ya (Pengelola Nilai) |
| KHS dan Kalender Akademik bukan komponen | Ya |
| Tanpa artifact, manifestation, delegation connector | Ya |
| Nama berkas dan folder sesuai pola P09, PNG menyertai .drawio | Ya |

---

## 5. Logbook

| Keputusan | Alasan |
|---|---|
| Nama komponen dan interface (LAB dan SIA) | Keputusan desain; alasan ada pada 3.5, 4.3, dan 4.4. |
| Pemisahan Pengelola Nilai dan Pengelola Mahasiswa | Tanggung jawab berbeda dan arah kebergantungan jelas dari asosiasi class (4.3). |
| Dependency Nilai → Mahasiswa | Berasal dari asosiasi class P8, bukan sequence (4.5). |
| KHS dan Kalender Akademik tidak digambar | Dokumen keluaran dan keputusan terbuka (4.6). |

**Catatan revisi mandiri:** (isi sendiri setelah membuka dan merapikan diagram di draw.io)

---

## 6. Kesimpulan

Component diagram LAB menghasilkan tiga komponen dan dua interface (Layanan Peminjaman dan Layanan Peralatan), sedangkan SIA menghasilkan tiga komponen dan dua interface (Layanan Nilai dan Layanan Mahasiswa). Seluruh operasi interface tertelusur ke nama method class Pertemuan 8, dependency digambar dari pemakai ke penyedia dengan alasan tertulis, dan tidak ada fungsi baru yang dikarang.

## 7. Berkas Hasil

```
04_model_analisis/P09/
  LAB/P09_2406048_LAB_component_v01.drawio  dan .png
  SIA/P09_2406048_SIA_component_v01.drawio  dan .png
```

## 8. Referensi
- Object Management Group. (2017). *OMG Unified Modeling Language, Version 2.5.1*.
- Jobsheet Praktikum Pertemuan 9, 8, 7, dan 5, IFRWP5149, Institut Teknologi Garut.
