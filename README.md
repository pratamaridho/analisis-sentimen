# Analisis Sentimen Ulasan Tokopedia dengan IndoBERT

Klasifikasi sentimen (negatif, netral, positif) pada 10.000 ulasan aplikasi Tokopedia di Google Play, memakai fine-tuning `indobenchmark/indobert-base-p1` dan membandingkan tiga skema pelatihan.

> **Catatan penting:** label sentimen **tidak** dibuat manusia. Label dibuat otomatis dengan kamus kata positif dan negatif (lexicon) pada teks yang sudah dibersihkan, lalu IndoBERT dilatih untuk memprediksinya. Akurasi di bawah mengukur seberapa baik model meniru kamus itu, bukan akurasi terhadap sentimen sebenarnya. Untuk klaim yang lebih kuat, perlu label manual pada sampel data.

## Alur

1. **Scraping** (`Scrapping_data.ipynb`): 10.000 ulasan terbaru `com.tokopedia.tkpd` (bahasa Indonesia) lewat `google-play-scraper`, disimpan sebagai `tokped_scrap.csv` (kolom `content` dan `score`).
2. **Pembersihan**: huruf kecil, hapus URL dan mention, ubah emoji jadi teks, normalisasi kata gaul lewat kamus.
3. **Pelabelan lexicon**: jumlah kata positif dibanding negatif menentukan label. Hasil: netral 4.690, positif 2.993, negatif 2.317.
4. **Fine-tuning** IndoBERT dengan Hugging Face `Trainer`, tiga skema (di bawah). Teks yang dimasukkan ke tokenizer adalah kolom `content` asli.
5. **Evaluasi**: akurasi, classification report, confusion matrix.

## Hasil

| Skema | Learning rate | Epoch | Split train/test | Akurasi train | Akurasi test |
| --- | --- | --- | --- | --- | --- |
| 1 | 5e-5 | 3 | 80/20 | 98,55% | 96,75% |
| 2 | 2e-5 | 5 | 80/20 | 98,66% | **97,20%** |
| 3 | 5e-5 | 5 | 70/30 | 99,49% | 96,97% |

Semua skema memakai batch size 16, warmup 500 langkah, weight decay 0,01, dan `load_best_model_at_end` berdasarkan akurasi. Skema 2 terbaik, dengan F1 sekitar 0,97 di ketiga kelas pada 2.000 data uji.

## Keterbatasan

- Label berasal dari lexicon, sehingga akurasi tinggi diharapkan dan tidak mencerminkan kemampuan memahami sentimen.
- Data uji juga dipakai untuk memilih checkpoint terbaik (`eval_dataset` sama dengan data uji akhir), jadi angka test sedikit optimistis. Belum ada data validasi terpisah.
- Selisih antar skema kecil (di bawah 0,5 poin) dan hanya dari satu kali pelatihan, tanpa seed berulang.
- Skema 3 mengubah rasio split sekaligus hyperparameter, sehingga tidak sepenuhnya sebanding dengan dua skema lain.
- Bobot model tidak disertakan di repositori.

## Cara menjalankan

```bash
pip install -r requirements.txt
```

Buka `Analisis_Sentimen_Model_Training.ipynb` di Colab (GPU disarankan) atau lokal. Dataset `tokped_scrap.csv` sudah ada di repositori. Untuk mengambil data baru, jalankan `Scrapping_data.ipynb`.

## Struktur

| File | Isi |
| --- | --- |
| `Scrapping_data.ipynb` | Scraping ulasan dari Google Play |
| `Analisis_Sentimen_Model_Training.ipynb` | Pembersihan, pelabelan, pelatihan, evaluasi |
| `tokped_scrap.csv` | Data ulasan mentah (10.000 baris) |
| `requirements.txt` | Dependensi Python |

Penulis: Muhammad Ridho Pratama (2025)
