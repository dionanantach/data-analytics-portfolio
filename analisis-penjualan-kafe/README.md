# Analisis Data Penjualan & Pola Transaksi Kafe

Eksplorasi data transaksi kafe sebanyak **175 transaksi** dengan total omzet **Rp 6.914.000**. Analisis ini dilakukan untuk memetakan menu penyumbang omzet terbesar, pola jam dan hari sibuk, preferensi pembayaran pelanggan, hingga evaluasi kinerja kasir.

## Isi Folder

- [`analisis_transaksi_kafe.ipynb`](./analisis_transaksi_kafe.ipynb) — Notebook utama berisi proses *data cleaning*, agregasi, dan visualisasi grafik.

## Pembersihan Data

Sebelum masuk ke tahap agregasi dan visualisasi, dilakukan beberapa perbaikan pada data mentah:
- Menghapus spasi berlebih di awal dan akhir teks pada kolom `menu` dan `kasir` (misalnya `"Kopi Susu Gula Aren "` yang sempat terpisah dari `"Kopi Susu Gula Aren"`).
- Menyeragamkan penulisan kategori `"Non Coffee"` menjadi `"Non-Coffee"`.
- Memperbaiki salah ketik `"Uknown"` menjadi `"Unknown"` pada kolom `metode_pembayaran`.

## Temuan Utama

### 1. Kontribusi Menu & Kategori
- **Coffee mendominasi pemasukan** dengan kontribusi **65,3%** atau **Rp 4.516.000**, diikuti **Non-Coffee** sebesar **23,4%** (**Rp 1.618.000**) dan **Pastry** sebesar **11,3%** (**Rp 780.000**).
- Tiga menu dengan omzet tertinggi adalah **Kopi Susu Gula Aren** (**Rp 1.606.000**), **Caffe Latte** (**Rp 1.200.000**), dan **Caramel Macchiato** (**Rp 840.000**).

### 2. Pola Hari & Jam Ramai
- **Dua puncak keramaian harian:** Transaksi naik di jam makan siang pukul **12.00** (20 transaksi), melandai di pukul **15.00** (8 transaksi), lalu memuncak pada sore hari pukul **16.00–17.00** (41 transaksi).
- **Performa per hari:** Hari **Senin** mencatat omzet tertinggi sebesar **Rp 1.271.000**, sedangkan **Kamis** (**Rp 875.000**) dan **Minggu** (**Rp 878.000**) menjadi hari paling landai.

### 3. Metode Pembayaran
- **62,3%** transaksi sudah menggunakan dompet digital, terdiri dari **QRIS (48,6%)** dan **GoPay (13,7%)**. Sisanya menggunakan **Cash (27,4%)** dan **Debit (7,4%)**.
- Terdapat **2,9%** (5 transaksi) dengan keterangan **Unknown** akibat kolom pembayaran terlewat saat pencatatan.

### 4. Kinerja Kasir
- Total omzet ketiga kasir cukup berimbang: **Budi** memimpin dengan **Rp 2.572.000** (67 transaksi), diikuti **Sari** sebesar **Rp 2.208.000** (58 transaksi), dan **Rina** sebesar **Rp 2.134.000** (50 transaksi).
- **Rina** mencatat rata-rata nilai belanja per struk tertinggi di kisaran **Rp 42.680**, lebih tinggi dibandingkan Budi dan Sari yang berada di rentang **Rp 38.000**.
- Dari 5 kasus input `Unknown`, **3 transaksi** berasal dari Budi, sedangkan Sari dan Rina masing-masing **1 transaksi**.

## Rekomendasi Operasional

- **Penjadwalan shift & persiapan stok:** Tambah personel di area bar dan kasir pada pukul **11.30–13.00** serta **15.30–18.00** (terutama hari Senin), sekaligus pastikan stok bahan baku Kopi Susu Gula Aren dan Caffe Latte disiapkan lebih banyak sebelum jam sibuk.
- **Paket bundling di jam sepi:** Buat promo *bundling* kopi dan pastry pada jam landai pukul **14.00–15.30** serta hari Kamis dan Minggu untuk menarik pengunjung sekaligus menaikkan porsi penjualan kategori Pastry.
- **Standardisasi POS & upselling:** Terapkan pola penawaran menu pendamping seperti yang dilakukan Rina ke kasir lainnya, serta wajibkan pengisian kolom metode pembayaran di sistem kasir sebelum transaksi selesai agar data `Unknown` tidak terulang.

## Tools

- Python 3
- Pandas
- Matplotlib & Seaborn
