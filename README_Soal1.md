# TK 2 — Soal 1: Optimisasi Rosenbrock

File utama: `TK2_Soal1_A.ipynb`. Notebook ini memuat keseluruhan kode untuk butir (i) pemilihan metode pencarian langkah, butir (ii) dua varian Conjugate Gradient Method (FR dan PR+) serta dua varian Quasi-Newton (BFGS dan DFP), butir (iii) tabel perbandingan delapan percobaan, butir (iv) visualisasi Uji 1, dan butir (v) analisis hasil.

## Menjalankan

1. Gunakan Python 3.12 atau yang kompatibel. Lingkungan yang dipakai untuk menghasilkan angka pada bagian awal: Python 3.12.5, NumPy 2.5.4, pandas 2.2.3, nbformat 5.11.1, nbclient 0.11.0, ditambah `matplotlib` untuk pembuatan grafik butir (iv).
2. Pasang `numpy`, `pandas`, `matplotlib`, `notebook` (atau `jupyterlab`) bila belum tersedia.
3. Buka notebook di Jupyter atau VS Code, pilih kernel Python 3, lalu **Restart & Run All**. Semua data titik awal didefinisikan di dalam notebook; tidak ada berkas data tambahan.
4. Periksa bahwa seluruh validasi selesai tanpa galat: gradien analitik cocok dengan beda pusat pada tiga titik uji, titik minimum $x^* = (1, 1)$ berhenti pada 0 iterasi untuk CGM maupun Quasi-Newton, dan seluruh hasil uji eksperimen berstatus `converged=True`.

Kriteria berhenti: `‖∇f(x_k)‖₂ ≤ 10⁻⁶` atau 10.000 iterasi. Line search pilihan untuk percobaan lanjutan adalah **binary search** (toleransi lebar interval `10⁻⁶`). Hitungan `nf`/`ng` hanya mencakup pemanggilan `prob.f`/`prob.grad` dalam solver, termasuk line search. Nilai `f akhir` dari `f_raw` digunakan untuk pelaporan dan tidak menambah `nf`. Karena binary search mengevaluasi turunan arah dari gradien, `nf=0` pada barisnya.

## Struktur Notebook & Arsitektur Kode

- **Setup & Validasi Gradien:** Definisi `TOL`, `MAX_ITER`, `STARTS`, `X_STAR`, fungsi `norm2`, `f_raw`, serta kelas `Rosenbrock` untuk pencatatan `nf` dan `ng` terpisah, diikuti validasi gradien analitik menggunakan beda pusat.
- **Line Search (`binary_search`, `armijo`):** Antarmuka `ls(prob, x, d, g, fx) -> alpha`. `fx=None` untuk binary search dan nilai `f(x)` tersimpan untuk Armijo. Hasil perbandingan dicatat pada `table_i`.
- **Solver CGM (`beta_fr`, `beta_prplus`, `cgm`):** Mengembalikan kamus berisi `x`, `f`, `gnorm`, `iters`, `nf`, `ng`, `path`, `gnorms`, `restarts`, dan `converged`. Empat baris hasil CGM disimpan dalam `table_ii_cgm`.
- **Solver Quasi-Newton (`update_bfgs`, `update_dfp`, `quasi_newton`):** Menggunakan pembaruan aproksimasi invers Hessian $H_k \approx B_k^{-1}$ dengan $s_k = x_{k+1} - x_k$ dan $y_k = g_{k+1} - g_k$ melalui operasi dasar NumPy (`np.outer` dan `@`) tanpa pustaka pemecah sistem linear. Mengembalikan `x`, `f`, `gnorm`, `iters`, `nf`, `ng`, `path`, `gnorms`, `resets`, dan `converged`.
- **Tabel Gabungan (`table_iii`):** Menggabungkan `table_ii_cgm` dan `table_ii_qn` menjadi delapan baris penuh untuk butir (iii), diurutkan berdasarkan nomor uji.
- **Visualisasi (`gambar/soal1_uji1_visualisasi.png`):** Plot dua panel berdampingan untuk Uji 1 yang membandingkan CGM (PR+) dan Quasi-Newton (BFGS) pada kontur logaritmik fungsi Rosenbrock serta kurva konvergensi $\log_{10}\|\nabla f(x_k)\|_2$ terhadap iterasi $k$.

Perhatian eksekusi: hindari mendefinisikan ulang fungsi dengan nama yang sama. Urutan sel harus tetap setup → line search → CGM → tabel CGM → Quasi-Newton → tabel gabungan → visualisasi & analisis. Program akhir kelompok dan README ini perlu disertakan dalam ZIP pengumpulan bersama laporan PDF dan Pakta Integritas bertanda tangan sesuai petunjuk tugas[cite: 4, 13].