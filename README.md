# StudioAI: Eksperimen Generative AI dengan Stable Diffusion

Proyek ini merupakan kumpulan eksperimen dan implementasi pipeline Generative AI menggunakan model Stable Diffusion. Fokus utama dari proyek ini adalah mengeksplorasi kemampuan model difusi dalam menghasilkan dan melakukan editing gambar secara terprogram melalui lingkungan Python.

## Ringkasan Proyek

Seluruh proses pengembangan, pengujian model, dan pembuatan antarmuka prototipe dilakukan di lingkungan Google Colab untuk memanfaatkan dukungan akselerasi GPU (T4/L4). Proyek ini mencakup alur kerja dari tahap riset pipeline hingga pembuatan antarmuka aplikasi sederhana.

## Isi Repositori

### 1. Notebook Eksperimen
Terletak di direktori `notebook/`, folder ini berisi dua komponen utama:

- Pipeline Submission: Dokumentasi teknis mengenai implementasi dasar Stable Diffusion, perbandingan hyperparameter (seperti Guidance Scale dan Inference Steps), hingga teknik editing gambar tingkat lanjut seperti Inpainting dan Outpainting.
- Streamlit Implementation: Notebook yang digunakan untuk membangun dan menjalankan prototipe aplikasi menggunakan Streamlit di dalam lingkungan Colab melalui bantuan tunnel (seperti Ngrok) untuk akses publik.

### 2. Fitur yang Dieksplorasi
- Text-to-Image: Pembuatan gambar berdasarkan deskripsi tekstual.
- Image-to-Image & Inpainting: Teknik memodifikasi bagian spesifik dari gambar menggunakan masking.
- Outpainting: Eksperimen memperluas bingkai gambar dengan menjaga konsistensi konteks.
- Optimasi Memori: Implementasi pembersihan cache GPU untuk menjaga stabilitas sesi di Google Colab.

## Cara Menjalankan

Karena proyek ini dirancang untuk dijalankan di Google Colab, Anda dapat mengikuti langkah berikut:
1. Unggah berkas `.ipynb` dari direktori `notebook/` ke Google Colab.
2. Pastikan jenis runtime diatur ke Python 3 dengan akselerasi GPU (T4 atau lebih tinggi).
3. Jalankan sel secara berurutan untuk menginstal dependensi dan memuat model dari Hugging Face.
4. Untuk mencoba antarmuka Streamlit, ikuti instruksi konfigurasi tunnel yang tersedia di dalam notebook terkait.

## Kredit

Proyek ini disusun oleh Muhammad Attan sebagai bagian dari Submission Proyek Akhir untuk program Belajar Fundamental Generative AI (BFGAI).
