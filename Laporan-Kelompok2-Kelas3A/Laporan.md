# Laporan-Kelompok2

**Kelas 3A-Kelompok 2:**

**1. Azmia El Fakhira Averus (1251170005)**

**2. Intania Arzaqina (1251170006)**

**3. Sarah Nabila Ramadhanti (1251170043)**

**4. Syifa Nayla Putri (1251170044)**

**5. Amelia Rizkitha Lathifah (1251170125)**

**6. Aisha Kamila (1251170132)**

## A. Pendahuluan ##

Pengurutan data adalah langkah krusial dalam pemrograman untuk mengatur data menurut urutan tertentu. Bubble Sort, Selection Sort, Insertion Sort memiliki mekanisme dan efisiensi yang berbeda saat merapikan data. Dokumen ini menganalisis ketiganya berdasarkan banyaknya operasi, waktu yang dibutuhkan untuk menjalankan, dan konsumsi memori pada dataset yang kecil.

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
