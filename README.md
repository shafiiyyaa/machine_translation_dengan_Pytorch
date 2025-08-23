# Implementasi Neural Machine Translation Menggunakan PyTorch

Repository ini menyajikan implementasi Neural Machine Translation (NMT) berbasis PyTorch, dengan memanfaatkan dataset bahasa Inggris–Indonesia.
Eksperimen dilakukan untuk melatih model Transformer melalui berbagai konfigurasi, seperti dropout, ukuran vocabulary, beam search, dan parameter lainnya.

---

## 📂 Konten Repository
- machine-translation-dengan-pytorch.ipynb → Notebook utama yang mencakup kode pelatihan, evaluasi, serta eksperimen.
- DAFTAR GAMBAR OUTPUT.pdf → Kompilasi hasil output dalam bentuk grafik, tabel, dan ilustrasi dari eksperimen yang dilakukan.

---

## 🚀 Panduan Penggunaan
1. Clone repository ini:
   ```bash
   https://github.com/shafiiyyaa/machine_translation_dengan_Pytorch.git

2. Install dependensi:
   pip install torch sentencepiece sacrebleu pandas matplotlib

3. Jalankan notebook:
   - Upload dataset English–Indonesian ke environment (misalnya Kaggle/Colab).
   - Buka dan jalankan machine-translation-by-pytorch.ipynb.

## 📊 Eksperimen
Eksperimen yang dilakukan meliputi:
- Pembersihan dan tokenisasi data
- Pembagian train/validation/test set
- Variasi ukuran vocab
- Pengaruh dropout terhadap performa model
- Evaluasi dengan SacreBLEU
- Perbandingan beam search size terhadap kualitas terjemahan

Detail hasil eksperimen dapat dilihat pada folder output.
