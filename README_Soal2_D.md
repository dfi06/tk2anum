# TK 2 Analisis Numerik — Soal 2: Prediksi Data Hilang (Peran D)

| Tugas | Isi |
|---|---|
| (v) | Visualisasi: Gambar 5.1 (kurva model) dan Gambar 5.2 (galat) |
| (vi) | Jumlah FLOP pembentukan dan evaluasi, diverifikasi dengan penghitung otomatis |
| (vii) | Waktu eksekusi pembentukan dan evaluasi (median 5 rangkaian × 100 panggilan) |
| (viii) | Angka pendukung analisis dan Gambar 8.1 |

## Cara menjalankan

Buka `TK2_Soal2_D.ipynb` lalu **Run All**.

Perlu Python 3.10 atau lebih baru dan `matplotlib` 3.6 atau lebih baru (`pip install matplotlib`).
`TK2_Soal2_C.ipynb` harus ada di folder yang sama. Notebook D membaca sel kode C dan menjalankannya
**tanpa perubahan**, lalu memeriksa bahwa koefisien, prediksi, dan norma ℓ2 identik dengan hasil
notebook C.

## Catatan library

Algoritma utama tetap fungsi dari notebook C. Notebook D hanya menambah:

| Modul | Kegunaan |
|---|---|
| `matplotlib` | menggambar grafik |
| `time.perf_counter_ns` | jam monoton beresolusi tinggi untuk Tugas (vii) |
| `ast`, `inspect` | instrumentasi kode untuk memverifikasi hitungan FLOP (vi) |
| `statistics`, `platform` | median, korelasi, dan informasi lingkungan eksekusi |

## Hasil yang seharusnya keluar

Gambar tersimpan di `gambar/`: `gambar_5_1.png`, `gambar_5_2.png`, dan `gambar_8_1.png` (PNG 300 dpi).

FLOP (tidak bergantung pada mesin; rumus dan penghitung otomatis harus sama, ada `assert`):

```
model                  pembentukan  evaluasi 5 titik
Polinomial d=2                  67                45
Polinomial d=3                 138                55
Polinomial d=4                 245                65
Polinomial d=5                 395                75
Polinomial d=6                 595                85
Polinomial d=7                 852                95
Polinomial d=8                1173               105
Polinomial d=9                1565               115
Spline linear                   27                25
Spline kubik natural          1052                60
```

Waktu eksekusi bergantung pada mesin, jadi angkanya akan sedikit berbeda dari laporan.
Polanya seharusnya tetap sama: waktu pembentukan naik seiring FLOP, dan evaluasi spline
lebih lambat daripada evaluasi polinomial.
