# Laporan-Kelompok2

**Kelas 3A-Kelompok 2:**

**1. Azmia El Fakhira Averus (1251170005)**

**2. Intania Arzaqina (1251170006)**

**3. Sarah Nabila Ramadhanti (1251170043)**

**4. Syifa Nayla Putri (1251170044)**

**5. Amelia Rizkitha Lathifah (1251170125)**

**6. Aisha Kamila (1251170132)**

## A. Pendahuluan ##

Sorting adalah proses mengurutkan data berdasarkan urutan tertentu. Pada eksperimen ini, dilakukan perbandingan tiga algoritma sorting, yaitu Bubble Sort, Selection Sort, dan Insertion Sort. Tujuannya adalah mengetahui perbedaan waktu eksekusi dan penggunaan memori dari ketiga algoritma menggunakan bahasa pemrograman C.

## B. Metode Eksperimen ##

1. Bubble Sort
2. Selection Sort
3. Insertion Sort

Ketiga program dibuat menggunakan bahasa C dan diuji dengan dataset yang sama, yaitu tujuh angka: `24, 56, 37, 41, 83, 77, 22`. Setiap algoritma bertugas mengurutkan angka dari yang terkecil hingga terbesar.
Waktu eksekusi diukur menggunakan fungsi `clock()`, sedangkan penggunaan memori diambil menggunakan `getrusage()` dengan nilai `ru_maxrss`. Pengukuran dilakukan pada laptop dan lingkungan yang sama.

## C. Hasil Eksperimen

Ketiga algoritma berhasil mengurutkan data menjadi `22, 24, 37, 41, 56, 77, 83`

| Algoritma | Waktu Eksekusi | Penggunaan RAM |
|---|---:|---:|
| Bubble Sort | 0,000035 detik | 1,57 MB|
| Selection Sort | 0,000032 detik | 1,49 MB |
| Insertion Sort | 0,000061 detik | 1,58 MB |

### Grafik Waktu Eksekusi

### Grafik Penggunaan RAM

## D. Analisis

## E. Version Controll
Pengelolaan perubahan kode dilakukan menggunakan Git sebagai version control. File program dipisahkan menjadi `bubblesort.c`, `selection.c`, dan `insertionsort.c` agar setiap algoritma dapat diperiksa dan dijalankan secara terpisah. Riwayat perubahan dapat dilihat melalui commit Git.

## F. Kesimpulan dan Rekomendasi
Berdasarkan percobaan dengan tujuh data, ketiga algotitma berhasil mengurutkan data dengan benar. Selection Sort memperoleh waktu eksekusi paling cepat dan penggunaan RAM paling rendah pada pengujian ini, maka Selection Sort menjadi pilihan terbaik berdasarkan hasil eksperimen yang dilakukan. Namun, untuk dataset yang lebih besar atau data yang sudah hampir terurut, hasilnya berbeda. Insertion Sort dapat menjadi pilihan yang baik untuk data kecil yang hampir terurut, sedangkan Bubble Sort dapat berhenti lebih awal jika data sudah terurut. Pengujian dengan jumlah dan susunan data yang lebih bervariasi diperlukan agar perbandingan menjadi lebih meyakinkan.
