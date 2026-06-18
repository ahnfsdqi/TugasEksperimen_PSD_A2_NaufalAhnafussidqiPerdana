# Tugas Eksperimen Pengolahan Sinyal Digital (PSD) - Kelas A2

## 👤 Identitas Mahasiswa
* **Nama:** Naufal Ahnafussidqi Perdana
* **NIM:** 452024611023
* **Kelas:** A2
* **Program Studi:** Teknik Informatika

---

## 📂 Struktur Eksperimen

Notebook ini dibagi menjadi 3 bagian utama dengan rincian operasi sebagai berikut:

### 🔹 Bagian A: Operasi pada Sinyal 1D
Fokus pada manipulasi sinyal diskrit dasar menggunakan representasi matematis dan grafis (`plt.stem`):
* **A.1 Membuat Sinyal Diskrit:** Membangkitkan sinyal sinusoidal ($x_1[n]$) dan sinyal Unit Step ($x_2[n]$).
* **A.2 Operasi Penjumlahan Sinyal:** Penjumlahan secara *element-wise* antara dua sinyal diskrit berbeda.
* **A.3 Operasi Penggeseran Sinyal:** Menggeser sinyal ke arah kanan (*Delay*) dan kiri (*Advance*).
* **A.4 Operasi Amplifikasi Sinyal:** Mengalikan amplitudo sinyal dengan suatu konstanta skalar.

### 🔹 Bagian B: Operasi pada Citra 2D
Menerapkan konsep pengolahan sinyal digital pada matriks dua dimensi berupa data citra menggunakan pustaka OpenCV dan Pillow:
* **B.1 Membaca dan Menampilkan Citra:** Memuat berkas gambar dalam mode *grayscale* maupun berwarna.
* **B.2 Operasi Penjumlahan Citra:** Melakukan kombinasi atau perpaduan nilai piksel antar-citra.
* **B.3 Operasi Penggeseran Citra (Translasi):** Menggeser posisi citra berdasarkan koordinat $\Delta i$ dan $\Delta j$.
* **B.4 Operasi Amplifikasi Citra:** Mengatur kecerahan citra melalui perkalian skalar nilai intensitas piksel.

### 🔹 Bagian C: Uji Sistem Linier
Melakukan pembuktian matematis dan eksperimental apakah suatu sistem bersifat linier melalui dua parameter:
* **C.1 Uji Homogenitas:** Memastikan sistem memenuhi sifat penskalaan skalar ($T\{a \cdot x[n]\} = a \cdot T\{x[n]\}$).
* **C.2 Uji Additivitas:** Memastikan sistem memenuhi sifat penjumlahan ($T\{x_1[n] + x_2[n]\} = T\{x_1[n]\} + T\{x_2[n]\}$).
