# TK 2 — Soal 1, bagian A

File utama: `TK2_Soal1_A_CGM.ipynb`. Notebook ini memuat seluruh kode untuk butir (i) dan dua varian CGM pada butir (ii), hasil tabel, serta antarmuka untuk anggota B.

## Menjalankan

1. Gunakan Python 3.12 atau yang kompatibel. Lingkungan yang dipakai untuk menghasilkan angka: Python 3.12.5, NumPy 2.5.4, pandas 2.2.3, nbformat 5.11.1, nbclient 0.11.0.
2. Pasang `numpy`, `pandas`, `notebook` (atau `jupyterlab`) bila belum tersedia.
3. Buka notebook di Jupyter, pilih kernel Python 3, lalu **Restart & Run All**. Semua data titik awal didefinisikan di dalam notebook; tidak ada berkas data tambahan.
4. Periksa bahwa tiga validasi selesai tanpa galat: gradien analitik, titik minimum sebagai kasus berhenti awal, dan seluruh delapan hasil uji `converged=True`.

Kriteria berhenti: `‖∇f(x_k)‖₂ ≤ 10⁻⁶` atau 10.000 iterasi. Line search pilihan untuk percobaan lanjutan adalah **binary search**. Hitungan `nf`/`ng` hanya mencakup pemanggilan `prob.f`/`prob.grad` dalam solver, termasuk line search. Nilai `f akhir` dari `f_raw` digunakan untuk pelaporan dan tidak menambah `nf`. Karena binary search mengevaluasi turunan arah dari gradien, `nf=0` pada barisnya.

## Serah-terima ke anggota B

- Salin sel fungsi `Rosenbrock`, `f_raw`, `norm2`, konstanta `STARTS`/`X_STAR`, `binary_search`, `armijo`, `beta_fr`, `beta_prplus`, dan `cgm` ke notebook gabungan. Jangan salin hasil angka secara manual; jalankan ulang.
- Antarmuka line search: `ls(prob, x, d, g, fx) -> alpha`. `fx=None` untuk binary search dan nilai `f(x)` tersimpan untuk Armijo.
- Hasil `cgm(...)` berisi `x`, `f`, `gnorm`, `iters`, `nf`, `ng`, `path`, `gnorms`, `restarts`, dan `converged`.
- Gunakan `table_i` untuk analisis pemilihan line search dan `table_ii_cgm` sebagai empat baris CGM pada tabel delapan baris butir (iii). Bagian B mengerjakan dua varian Quasi-Newton, tabel gabungan, visualisasi, dan analisis akhir.

Perhatian saat penggabungan: hindari mendefinisikan ulang fungsi dengan nama yang sama. Urutan sel harus tetap setup → line search → CGM → tabel. Program akhir kelompok dan README ini perlu disertakan dalam ZIP pengumpulan bersama laporan PDF sesuai petunjuk tugas.
