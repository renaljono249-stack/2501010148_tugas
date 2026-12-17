# Proyek Kunjungan Wisata Bali — dari Data Mentah sampai Dataset Final

**Mata Kuliah:** BIFP-243 Akuisisi dan Manajemen Data  
**Program Studi:** Informatika — INSTIKI  
**Dosen:** Dr. I Gede Totok Suryawan, S.Kom., M.T.  
**Nama:** Renala Febrian Jono  
**NIM:** 2501010148  
**Kelas:** IF-F

> Seluruh data merupakan data contoh fiktif untuk praktikum dan tidak memuat data pribadi.

## 1. Deskripsi Proyek

Proyek ini bertujuan mengolah data kunjungan wisata Bali mulai dari data mentah hingga menjadi dataset yang terstruktur dan siap dianalisis.

Tahapan pengerjaan meliputi pembersihan data, transformasi, integrasi, analisis, serta penyimpanan menggunakan SQLite dan JSON.

## 2. Struktur Folder

```text
Proyek_Kunjungan_Wisata_Bali/
├── Notebooks/
│   ├── 09_transformasi.ipynb
│   ├── 11_sqlite.ipynb
│   ├── 12_nosql_json.ipynb
│   └── Pertemuan10_Dataset_Final...
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   └── final/
├── docs/
├── logs/
├── reports/
│   └── figures/
├── src/
└── README.md
```

### Fungsi Folder

- `Notebooks/`: menyimpan notebook pengerjaan.
- `data/raw/`: menyimpan data mentah.
- `data/interim/`: menyimpan data hasil pembersihan.
- `data/processed/`: menyimpan data hasil transformasi.
- `data/final/`: menyimpan hasil akhir dan database.
- `docs/`: menyimpan dokumentasi dan metadata.
- `logs/`: menyimpan catatan proses pengolahan.
- `reports/figures/`: menyimpan grafik dan visualisasi.
- `src/`: menyimpan file SQL.

## 3. Tahapan Pengerjaan

| Tahapan | Proses |
|---|---|
| Data Cleaning | Membersihkan dan memvalidasi data. |
| Data Transformation | Mengubah dan menormalisasi data. |
| Data Integration | Menggabungkan data transaksi, destinasi, dan ulasan. |
| Data Analysis | Menghasilkan ringkasan dan visualisasi. |
| SQLite | Menyimpan dan menguji integritas database. |
| NoSQL JSON | Mengelola data dalam format JSON. |

## 4. Teknologi yang Digunakan

- Python
- Google Colab
- Pandas
- NumPy
- SQLite dan SQL
- JSON dan XML
- CSV dan Parquet
- Matplotlib

## 5. Cara Menjalankan

1. Unggah folder proyek ke Google Drive.
2. Buka notebook melalui Google Colab.
3. Sesuaikan lokasi folder proyek pada konfigurasi notebook.
4. Jalankan setiap cell secara berurutan.
5. Periksa hasil pengolahan pada folder `data/`.

Contoh lokasi folder:

```python
FOLDER_PROYEK = "/content/drive/MyDrive/DAM/Proyek_Kunjungan_Wisata_Bali"
```

## 6. Ketentuan Proyek

- Data mentah pada `data/raw/` tidak boleh diubah atau ditimpa.
- File provenance digunakan untuk dokumentasi dan pemeriksaan integritas data.
- Jangan menyimpan API key atau password di notebook.
- Simpan hasil pengolahan sesuai struktur folder.
- Jalankan notebook sesuai urutan ketergantungan data.

## 7. Hasil Akhir

Proyek menghasilkan data yang telah dibersihkan dan ditransformasi, dataset kunjungan wisata dalam format CSV dan Parquet, database SQLite, data JSON, dokumentasi, log, serta visualisasi analisis.

---

