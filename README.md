# Transformasi Data Event Budaya Bali

Repository ini merupakan dokumentasi dan implementasi tugas **Pertemuan 09 – Transformasi Data** pada mata kuliah **Akuisisi dan Manajemen Data (BIFP-243)**, Program Studi Informatika, INSTIKI.

Nama : I Gusti Ngurah Dwi Andika Putra (2501010016)

Proyek ini berfokus pada proses transformasi dataset transaksi tiket event budaya di Bali untuk menghasilkan data yang lebih konsisten, terstruktur, dan siap digunakan dalam analisis lebih lanjut.

---

## 1. Deskripsi Proyek

Data transaksi sering kali memiliki berbagai permasalahan, seperti penulisan kategori yang tidak konsisten, format tanggal yang berbeda, teks komentar yang belum terstandarisasi, serta data yang belum memiliki fitur pendukung analisis.

Pada proyek ini dilakukan serangkaian proses transformasi terhadap dataset event budaya Bali, mulai dari normalisasi kategori, parsing tanggal, pembersihan teks, pembuatan fitur turunan, perubahan bentuk data (*reshaping*), hingga normalisasi skala numerik.

Seluruh proses dikerjakan menggunakan Python dan didokumentasikan dalam Jupyter Notebook agar dapat dijalankan ulang serta diperiksa kembali.

## 2. Informasi Dataset

| Keterangan | Deskripsi |
|---|---|
| Nama dataset | `event_budaya_bersih.csv` |
| Domain | Pariwisata dan event budaya Bali |
| Jumlah data | 150 transaksi |
| Jenis data | Data transaksi tiket event budaya |
| Format | CSV |
| Sifat data | Data contoh (fiktif) |
| Informasi pribadi | Tidak memuat data pribadi |

Dataset digunakan sebagai bahan praktikum transformasi data, bukan sebagai representasi statistik resmi pariwisata Bali.

## 3. Tujuan Proyek

1. Menyeragamkan kategori data menggunakan pemetaan (*mapping*) eksplisit.
2. Mengubah format tanggal menjadi tipe data datetime dan menghasilkan komponen waktu.
3. Melakukan normalisasi teks pada komentar pengunjung.
4. Membuat fitur turunan (*derived features*) untuk mendukung analisis.
5. Mengubah struktur data dari format wide ke long.
6. Membandingkan metode scaling Min-Max dan Z-Score.
7. Mendokumentasikan setiap proses agar transformasi dapat direproduksi.

## 4. Tahapan Transformasi Data

### A. Normalisasi Kategori

Dilakukan standardisasi pada dua kolom utama:

- `jenis_tiket`: Reguler, VIP, dan Pelajar.
- `asal_pengunjung`: Domestik dan Mancanegara.

Variasi penulisan seperti `Student`, `lokal`, dan `WNA` disatukan menggunakan mapping eksplisit. Nilai yang tidak dikenali diberi label `Tidak Diketahui` agar dapat diperiksa lebih lanjut.

### B. Parsing Tanggal dan Ekstraksi Waktu

Kolom `tanggal_event` memiliki format tanggal yang berbeda, yaitu:

- `YYYY-MM-DD`
- `DD/MM/YYYY`

Kedua format dikonversi secara eksplisit menjadi datetime. Selanjutnya dibuat komponen waktu seperti tahun, bulan, nama bulan, kuartal, hari, minggu ke-, dan penanda akhir pekan.

Proyek ini juga menambahkan penanda konteks kalender Bali, seperti musim liburan, hari libur, serta periode Galungan dan Kuningan.

### C. Normalisasi Teks

Kolom `komentar` diproses melalui beberapa tahapan:

- Case folding atau mengubah huruf menjadi lowercase.
- Membersihkan tanda baca dan spasi berlebih.
- Menghapus stopword Bahasa Indonesia.
- Mengidentifikasi emotikon sedih.
- Mengelompokkan sentimen komentar menjadi Positif, Negatif, Netral, dan Campuran.
- Mengelompokkan topik komentar berdasarkan kata kunci.

### D. Pembuatan Derived Features

Sebanyak **15 fitur turunan** dibuat dan didokumentasikan berdasarkan kebutuhan analisis.

Beberapa fitur yang dihasilkan:

| Fitur | Kegunaan |
|---|---|
| `total_pembayaran` | Menghitung nilai pembayaran transaksi |
| `segmen_pembelian` | Mengelompokkan pembelian individu dan rombongan |
| `tier_harga` | Mengelompokkan tingkat harga tiket |
| `durasi_jam` | Mengubah durasi menit menjadi jam |
| `kategori_durasi` | Mengelompokkan durasi pertunjukan |
| `harga_per_menit` | Menghitung rasio harga terhadap durasi |
| `kumulatif_tiket_event` | Memantau akumulasi penjualan tiket |
| `high_season` | Mengidentifikasi periode musim liburan |
| `hari_libur` | Menandai transaksi pada hari libur |
| `sentimen_komentar` | Mengidentifikasi sentimen pengunjung |
| `topik_komentar` | Mengelompokkan topik komentar |
| `pendapatan_harian_ma7` | Menghitung rata-rata pendapatan bergerak 7 hari |
| `delta_pendapatan_harian` | Mengukur perubahan pendapatan harian |

Daftar lengkap 15 fitur, teknik transformasi, dan alasan penggunaannya tersedia di `docs/kamus_fitur_turunan.csv`.

### E. Reshape Data: Wide dan Long

Data diubah ke dalam dua bentuk:

- **Wide:** Setiap event menjadi satu baris, sedangkan kategori asal pengunjung menjadi kolom.
- **Long:** Setiap kombinasi event dan asal pengunjung menjadi satu baris.

Kedua format divalidasi dengan membandingkan total tiket untuk memastikan tidak ada perubahan jumlah data akibat proses reshape.

### F. Scaling Numerik

Dilakukan perbandingan dua metode scaling pada kolom `total_pembayaran`:

1. **Min-Max Scaling:** Mengubah nilai ke rentang 0 sampai 1.
2. **Z-Score Scaling:** Menstandarkan nilai berdasarkan rata-rata dan simpangan baku.

Parameter scaling disimpan agar dapat digunakan kembali. Notebook juga mendemonstrasikan penerapan parameter berdasarkan data latih untuk menghindari data leakage.

## 5. Struktur Repository

```text
tugas9/
│
├── data/
│   ├── interim/
│   │   └── event_budaya_bersih.csv
│   │
│   └── processed/
│       ├── event_budaya_transformed.csv
│       ├── kunjungan_event_long.csv
│       ├── kunjungan_event_wide.csv
│       └── pendapatan_harian.csv
│
├── docs/
│   ├── mapping_kategori.json
│   ├── kamus_fitur_turunan.csv
│   ├── scaler_params.json
│   └── catatan_transformasi.json
│
├── notebook/
│   └── Pertemuan09_Transformasi_Data_Event_Budaya.ipynb
│
├── reports/
│   └── figures/
│       ├── tren_pendapatan_ma7.png
│       ├── tiket_per_event_asal.png
│       └── perbandingan_scaling.png
│
└── README.md
```

*Catatan: Berkas dataset dan hasil transformasi akan tersedia pada folder masing-masing setelah dimasukkan dan notebook dijalankan hingga selesai.*

## 6. Teknologi dan Library

Proyek ini menggunakan beberapa teknologi dan library Python:

- **Python** – Bahasa pemrograman utama.
- **Pandas** – Pengolahan dan transformasi data.
- **NumPy** – Operasi numerik.
- **Matplotlib** – Visualisasi data.
- **Jupyter Notebook / Google Colab** – Lingkungan pengerjaan dan dokumentasi kode.

## 7. Cara Menjalankan Proyek

1. Clone repository ini ke lingkungan kerja:

   ```bash
   git clone https://github.com/igustingurahdwiandikaputra-code/tugas9.git
   ```

2. Masuk ke direktori proyek:

   ```bash
   cd tugas9
   ```

3. Pastikan dataset `event_budaya_bersih.csv` tersedia di:

   ```text
   data/interim/event_budaya_bersih.csv
   ```

4. Buka notebook berikut menggunakan Google Colab atau Jupyter Notebook:

   ```text
   notebook/Pertemuan09_Transformasi_Data_Event_Budaya.ipynb
   ```

5. Jalankan seluruh sel notebook secara berurutan menggunakan fitur **Run All**.

6. Setelah proses selesai, hasil transformasi, dokumentasi, dan visualisasi akan tersimpan pada folder `data/processed`, `docs`, dan `reports/figures`.

## 8. Validasi dan Dokumentasi

Untuk memastikan proses transformasi berjalan dengan benar, notebook dilengkapi pemeriksaan otomatis, antara lain:

- Memastikan jumlah data tetap 150 baris.
- Memastikan ID tiket bersifat unik.
- Memastikan seluruh tanggal berhasil dikonversi.
- Memastikan kategori hasil mapping sesuai dengan kategori yang ditentukan.
- Memastikan total pembayaran sesuai dengan jumlah tiket dikalikan harga satuan.
- Memastikan total tiket pada format wide dan long tetap konsisten.
- Memastikan hasil Min-Max berada pada rentang 0–1 untuk data yang digunakan saat fitting.

Selain itu, dilakukan pemeriksaan k-anonymity sebagai pengenalan terhadap risiko identifikasi ulang melalui kombinasi atribut data.

## 9. Hasil Akhir

Proyek ini menghasilkan dataset yang telah melalui proses transformasi dan memiliki struktur yang lebih konsisten untuk kebutuhan analisis.

Hasil utama pengerjaan meliputi:

- Dataset transaksi yang telah ditransformasi.
- Dataset dalam format wide dan long.
- Sebanyak 15 fitur turunan beserta dokumentasinya.
- Parameter scaling Min-Max dan Z-Score.
- Dokumentasi mapping kategori dan catatan transformasi.
- Visualisasi tren pendapatan, penjualan tiket, dan perbandingan scaling.

## 10. Penutup

Melalui proyek ini, proses transformasi data diterapkan secara bertahap dengan memperhatikan konsistensi, validasi, dokumentasi, dan reproduksibilitas.

Hasil pengerjaan diharapkan dapat menjadi dasar untuk proses analisis data berikutnya, khususnya dalam memahami pola transaksi tiket dan karakteristik event budaya di Bali.

---

**Mata Kuliah:** Akuisisi dan Manajemen Data (BIFP-243)  
**Pertemuan:** 09 – Transformasi Data  
**Program Studi:** Informatika  
**Institusi:** INSTIKI  
**Tahun:** 2026
