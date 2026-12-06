# Analisis Penjualan E-Commerce Olist (Brasil)

Analisis data eksplorasi (EDA) pada sekitar 99 ribu pesanan marketplace Olist periode 2016-2018, menggunakan Python dan Pandas.

## Pertanyaan yang dijawab
1. Bagaimana tren omset dari waktu ke waktu?
2. Kategori produk apa yang paling besar kontribusinya?
3. Kapan pelanggan paling aktif berbelanja?
4. Wilayah mana yang paling besar kontribusinya, dan bagaimana pengirimannya?
5. Apakah keterlambatan pengiriman memengaruhi skor ulasan?

## Temuan utama
- **Tren omset:** omset bulanan tertinggi terjadi pada November 2017, sebesar R$ 1,15 juta. Waktunya bertepatan dengan periode Black Friday, tetapi data ini tidak cukup untuk membuktikan penyebabnya.
- **Kategori:** `health_beauty` (kesehatan dan kecantikan) teratas dengan omset R$ 1,41 juta, diikuti `watches_gifts` dan `bed_bath_table`. Sepuluh kategori teratas menyumbang 62,4% dari total omset.
- **Waktu belanja:** hari tersibuk adalah Senin, dan jam tersibuk pukul 16:00.
- **Wilayah:** negara bagian SP (São Paulo) menyumbang 37,4% omset. Di antara 10 negara bagian teratas, pengiriman tercepat di SP (rata-rata 8,8 hari) dan terlama di BA (19,3 hari).
- **Pengiriman:** median lama pengiriman 10,2 hari, dan 92,2% pesanan tiba sesuai estimasi.
- **Kepuasan:** skor ulasan rata-rata 4,29 untuk pesanan tepat waktu, dan turun menjadi 2,58 untuk pesanan yang terlambat.

## Langkah analisis
1. Mengambil data dari Kaggle dengan `kagglehub`.
2. Memeriksa nilai kosong dan status pesanan, lalu hanya memakai pesanan `delivered`.
3. Membuat tabel per pesanan dan per item agar tidak terjadi penghitungan ganda.
4. Analisis dan visualisasi: tren bulanan, kategori, heatmap hari dan jam, wilayah, pengiriman, ulasan, metode pembayaran.

## Cara menjalankan
1. Buka `ecommerce_analysis.ipynb` di [Google Colab](https://colab.research.google.com).
2. Pilih **Runtime > Run all**. Data diunduh otomatis dari Kaggle.

Untuk menjalankan di komputer sendiri:
```bash
pip install pandas numpy matplotlib seaborn kagglehub
```

## Keterbatasan
- Hanya pesanan berstatus `delivered` yang dianalisis, sehingga pembatalan tidak tercermin.
- Korelasi antara keterlambatan dan skor ulasan tidak membuktikan sebab-akibat. Kualitas produk dan penjual juga berpengaruh.
- Omset mencakup ongkos kirim dan dinyatakan dalam real Brasil (R$), bukan pendapatan bersih platform.

## Sumber data
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) di Kaggle.

## Penulis
Andre Musari | [GitHub](https://github.com/andremusari276-coder) | [LinkedIn](https://linkedin.com/in/andr0031)
