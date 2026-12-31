# FPB Algoritma Euclidean: Penyederhanaan Rasio Kapasitas Pengiriman Antar Rute

Aplikasi web untuk membandingkan **Euclidean Iteratif** dan **Euclidean Rekursif** dalam mencari FPB dari kapasitas pengiriman dua rute.

**Mata Kuliah:** Analisis Kompleksitas Algoritma
**Kelas / Kelompok:** SE-49-03 / OTWSumaCumlaude

| Nama | NIM |
|---|---|
| Gusti Dwi Pangestu | 103022500098
| Muhammad Hafizh Ala'uddin Dzaky | 103022500119
| Wahyu Setyo Prabowo | 103022500018

---

## 1. Deskripsi Studi Kasus

Perbandingan kapasitas dua rute pengiriman sulit dibaca jika angkanya besar. Dengan membagi keduanya dengan FPB, diperoleh rasio paling sederhana yang mudah dipakai untuk membandingkan beban antar rute.

Contoh: Rute A = 120 paket dan Rute B = 180 paket. FPB(120, 180) = 60, sehingga rasionya **2 : 3**.

- **Input:** dua bilangan bulat positif (kapasitas Rute A dan Rute B)
- **Output:** FPB dan rasio sederhana
- **Sumber data:** [Amazon Delivery Dataset](https://www.kaggle.com/datasets/sujalsuthar/amazon-delivery-dataset)

> **Asumsi:** aplikasi belum membaca dataset tersebut. Kapasitas kedua rute diisi manual lewat form, dan benchmark memakai bilangan uji yang dibentuk dari rumus.

## 2. Algoritma yang Digunakan

Keduanya memakai sifat yang sama:

```text
FPB(a, b) = FPB(b, a mod b)
FPB(a, 0) = a
```

### 2.1 Euclidean Iteratif

Mengulang operasi sisa bagi dengan `while` sampai sisanya nol.

```javascript
function gcdIterative(a, b) {
    while (b !== 0) {
        let remainder = a % b;
        a = b;
        b = remainder;
    }
    return a;
}
```

**Relevansi:** menyelesaikan penyederhanaan rasio dengan memori tambahan yang tetap.

### 2.2 Euclidean Rekursif

Fungsi memanggil dirinya sendiri dengan pasangan `(b, a mod b)` sampai `b = 0`.

```javascript
function gcdRecursive(a, b) {
    if (b === 0) return a;
    return gcdRecursive(b, a % b);
}
```

**Relevansi:** menyelesaikan masalah yang sama dengan kode yang mengikuti definisi matematisnya, sehingga menjadi pembanding yang adil untuk versi iteratif.

## 3. Cara Menjalankan Aplikasi

Tidak perlu instalasi. Yang dibutuhkan hanya peramban modern.

```bash
git clone https://github.com/hapisthea/OtwSumaCumlaude_SE-49-03_Menyederhanakan-rasio-kapasitas-pengiriman-antar-rute.git
cd OtwSumaCumlaude_SE-49-03_Menyederhanakan-rasio-kapasitas-pengiriman-antar-rute
```

1. Buka `index.html` di peramban.
2. Isi kapasitas Rute A dan Rute B, lalu klik **Hitung FPB dan Rasio**.
3. Klik Jalankan Benchmark untuk menampilkan grafik. Tombol Hapus Grafik mengosongkannya.


## 4. Screenshot Aplikasi

### 4.1 Halaman Utama

![Halaman Utama](4.1_halaman_utama.png)

Berisi judul studi kasus, form input, dan hasil perhitungan.

### 4.2 Input Data

![Input Data](4.2_input_data.png)

Kapasitas dapat diisi manual melalui form input.

### 4.3 Hasil Perhitungan

![Hasil Perhitungan](4.3_hasil_perhitungan.png)

Menampilkan FPB dari kedua algoritma, rasio sederhana, dan langkah perhitungan versi iteratif.

## 5. Grafik Perbandingan Running Time

[Grafik perbandingan running time]

**Metode pengujian**
- Untuk tiap n dipakai satu pasangan bilangan: a = n × 997 dan b = (n − 1) × 991.
- Tiap algoritma dipanasi 100 kali, lalu dijalankan 20.000 kali. Waktu total dibagi 20.000.
- Versi iteratif selalu diukur lebih dulu, lalu versi rekursif.

**Lingkungan pengujian:** Linux, Intel Xeon 2,30 GHz (2 core), RAM 7,8 GB, Chromium 159 (headless).

Di sini n adalah pembentuk bilangan uji, bukan kapasitas itu sendiri dan bukan jumlah baris dataset.

| n | Rata-rata langkah modulo | Iteratif (ns) | Rekursif (ns) | Rekursif / Iteratif |
|---:|---:|---:|---:|---:|
| 100 | 3,93 | 53,5 | 69,5 | 1,30 |
| 1.000 | 5,79 | 76,5 | 98,5 | 1,29 |
| 5.000 | 7,19 | 90,5 | 118,0 | 1,30 |
| 10.000 | 7,76 | 97,0 | 130,0 | 1,34 |
| 50.000 | 9,22 | 113,0 | 154,5 | 1,37 |
| 100.000 | 9,70 | 113,0 | 157,0 | 1,39 |

Jumlah langkah modulo dihitung terpisah dari pasangan bilangan di atas; aplikasi tidak menampilkannya.

## 6. Kelas Kompleksitas

| Algoritma | Best case | Average case | Worst case | Ruang tambahan |
|---|---|---|---|---|
| Iteratif | O(1) | O(log min(a,b)) | O(log min(a,b)) | O(1) |
| Rekursif | O(1) | O(log min(a,b)) | O(log min(a,b)) | O(log min(a,b)) |

**Penjelasan**
- **Operasi dasar:** modulo (`a % b`).
- **Best case:** salah satu bilangan habis membagi yang lain, sehingga hanya perlu satu atau dua langkah.
- **Worst case:** terjadi pada dua bilangan Fibonacci berurutan. Secara umum, setiap dua langkah nilai bilangan berkurang lebih dari setengahnya, sehingga jumlah langkahnya logaritmik.
- **Ruang:** versi rekursif menyimpan satu frame di call stack untuk setiap pemanggilan.

Analisis ini menganggap satu operasi modulo berbiaya konstan, yang wajar untuk rentang angka yang diuji.

## 7. Analisis Perbandingan

**Hasil empiris.** Versi iteratif lebih cepat pada semua ukuran. Versi rekursif membutuhkan waktu sekitar 1,3 sampai 1,4 kali lebih lama.

**Kesesuaian dengan teori.** Saat n naik 1.000 kali (100 ke 100.000), rata-rata langkah naik sekitar 2,5 kali, dan waktu naik sekitar 2,1 kali (iteratif) serta 2,3 kali (rekursif). Pertumbuhan yang jauh lebih lambat daripada n ini sesuai dengan O(log min(a,b)).

**Mengapa berbeda padahal kelasnya sama?** Big-O mengabaikan faktor konstanta. Kedua versi melakukan operasi modulo yang sama banyaknya, tetapi versi rekursif kemungkinan menanggung biaya tambahan dari pemanggilan fungsi dan call stack.

**Keterbatasan.** 
- Hanya satu pasangan bilangan per n.
- Waktu yang diukur sangat kecil, sedangkan ketelitian performance.now() di peramban terbatas.
- Hasil dipengaruhi optimasi mesin JavaScript, urutan pengujian, dan beban komputer. Nilai n = 100 yang relatif tinggi mungkin karena diukur paling awal.

**Kesimpulan.** Versi iteratif lebih tepat untuk studi kasus ini karena memakai ruang O(1) dan lebih cepat pada median pengujian. Versi rekursif tetap layak karena kodenya ringkas dan selisihnya tidak terasa oleh pengguna untuk satu perhitungan.

## 8. Referensi

1. Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). *Introduction to algorithms* (4th ed.). MIT Press.
2. Knuth, D. E. (1997). *The art of computer programming, Vol. 2: Seminumerical algorithms* (3rd ed.). Addison-Wesley.
3. Levitin, A. (2012). *Introduction to the design and analysis of algorithms* (3rd ed.). Pearson.
4. Suthar, S. (n.d.). *Amazon delivery dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/sujalsuthar/amazon-delivery-dataset
