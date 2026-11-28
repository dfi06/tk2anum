# TK 2 Analisis Numerik — Soal 2: Prediksi Data Hilang (Peran C)

| Tugas | Isi |
|---|---|
| (i) | Polinomial basis standar derajat 2–9 lewat sistem Vandermonde |
| (ii) | Spline linear |
| (iii) | Spline kubik natural (algoritma Timothy Sauer) |
| (iv) | Prediksi pada lima waktu uji, galat absolut, dan norma ℓ2 |

## Cara menjalankan

Buka `TK2_Soal2_C.ipynb` lalu **Run All**. 

Perlu Python 3.

## Catatan library

Algoritma utama ga pakai library:

| Fungsi | Kegunaan |
|---|---|
| `gauss_pivot` | eliminasi Gauss berpivot parsial + substitusi mundur |
| `horner` | evaluasi polinomial dengan skema Horner |
| `spline_kubik_natural` | pembentukan spline kubik natural |
| `eval_spline` | evaluasi spline pada koordinat lokal |

Modul yang diimpor hanya `math`. Tidak memakai numpy atau library alin.

## Hasil yang seharusnya keluar

Norma ℓ2 galat pada lima titik uji:

```
Spline kubik natural   0.090775
Spline linear          0.180872
Polinomial d=4         0.334840
Polinomial d=8         0.547799
Polinomial d=5         0.579411
Polinomial d=2         0.646154
Polinomial d=3         0.662130
Polinomial d=6         0.861025
Polinomial d=7         0.906319
Polinomial d=9         1.243136
```

