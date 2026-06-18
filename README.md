readme_content = """# Eksperimen Pengolahan Sinyal Digital (PSD)

Dokumentasi ini berisi laporan praktikum dan eksperimen Pengolahan Sinyal Digital (PSD) untuk sinyal diskrit 1-Dimensi (1D) serta operasi spasial pada citra 2-Dimensi (2D). Seluruh eksperimen diimplementasikan menggunakan Python di dalam Jupyter Notebook.

---

## 📂 Struktur Eksperimen

### Bagian A: Operasi pada Sinyal 1D
* **A.1 Membuat Sinyal Diskrit:** Pembangkitan sinyal diskrit sinusoidal $x_1[n] = \\sin(0.25 \\pi n)$ dan sinyal *Unit Step* $x_2[n]$ dengan kondisi kontingensi $n \\geq 8$.
* **A.2 Operasi Penjumlahan Sinyal:** Penjumlahan dua sinyal secara *element-wise* untuk melihat superposisi amplitudo sinyal asli.
* **A.3 Operasi Penggeseran Sinyal (Time Shifting):** Implementasi fungsi kustom untuk pergeseran sinyal (*advance* dan *delay*) guna menganalisis pergeseran waktu fasa sinyal diskrit.

### Bagian B: Operasi pada Citra 2D
* **B.1 Penggeseran Citra (Spasial):** Implementasi transformasi translasi 2D menggunakan matriks transformasi Affine `cv2.warpAffine` dengan pergeseran arah vertikal ($\Delta i$) dan horizontal ($\Delta j$).

---

## 🛠️ Prasyarat & Library

Proyek ini memerlukan beberapa library Python untuk komputasi numerik, visualisasi, dan pengolahan citra. Pastikan Anda telah menginstalnya sebelum menjalankan notebook:

```bash
pip install numpy matplotlib opencv-python pillow
