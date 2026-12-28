# Implementasi DBSCAN Secara In-Database untuk Segmentasi Pelanggan

Tugas Akhir Teknik Informatika, Institut Teknologi Sumatera (ITERA)


## Tentang Penelitian
Penelitian ini menerapkan algoritma DBSCAN langsung di dalam PostgreSQL
menggunakan SQL, tanpa memindahkan data ke alat analisis lain. Hasilnya
dibandingkan dengan DBSCAN di Python (scikit-learn).

Yang dibandingkan:
- Kualitas klaster (Silhouette Score dan Davies-Bouldin Index)
- Waktu eksekusi

## Dataset
[Marketing Insights for E-Commerce Company (Kaggle)](https://www.kaggle.com/datasets/rishikumarrajvansh/marketing-insights-for-e-commerce-company)

File yang dipakai:

| File | Isi yang digunakan |
|---|---|
| `Online_Sales.csv` | Data transaksi (ID pelanggan, ID transaksi, tanggal, jumlah, harga) |
| `CustomersData.xlsx` | Data pelanggan (ID, gender, lokasi, lama berlangganan) |

File lain di dataset (`Discount_Coupon.csv`, `Marketing_Spend.csv`,
`Tax_amount.xlsx`) tidak digunakan.

## Alur
1. Impor data ke PostgreSQL
2. Pembersihan data dan pembentukan tabel RFM
3. DBSCAN in-database
4. DBSCAN dengan scikit-learn
5. Evaluasi dan perbandingan

## Lingkungan
- PostgreSQL 18.6
- Python 3.14
- Manjaro Linux

## Struktur Folder
```
├── data/         # dataset 
├── sql/          # skema, RFM, DBSCAN
├── python/       # baseline scikit-learn
├── results/      # hasil evaluasi
└── README.md
```

## Cara Menjalankan
Menyusul setelah skrip selesai.

## Penulis
Nadya Shafwah Yusuf
Pembimbing: Rajif Agung Yunmar