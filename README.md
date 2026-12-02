# Praktikum Pengolahan Citra dan Visualisasi Python

Project ini berisi rangkaian latihan Python dari konsep pemrograman dasar, visualisasi data, hingga pengolahan citra digital dan pemrosesan video menggunakan webcam. Materi dibagi ke dalam lima praktikum yang saling berurutan:

| File | Fokus utama |
| --- | --- |
| [`praktikum1.py`](./praktikum1.py) | Dasar Python, input/output, perulangan, dan fungsi |
| [`praktikum2.py`](./praktikum2.py) | Visualisasi data dengan NumPy dan Matplotlib |
| [`praktikum3.py`](./praktikum3.py) | Konvolusi citra dan filter smoothing |
| [`praktikum4.py`](./praktikum4.py) | Operasi morfologi erosi dan dilasi |
| [`praktikum5.py`](./praktikum5.py) | Segmentasi warna HSV, opening, dan webcam |

> Sebagian script diekspor dari Google Colab. Oleh karena itu, beberapa bagian masih menggunakan `google.colab.drive`, path `/content/drive`, serta nama file aset yang harus disiapkan terlebih dahulu.

## Tujuan Pembelajaran

Setelah menyelesaikan project ini, pengguna diharapkan mampu:

- memahami struktur dasar program Python;
- menggunakan NumPy untuk membentuk dan mengolah data numerik;
- membuat grafik garis, diagram batang, diagram pie, dan subplot;
- membaca serta menampilkan citra menggunakan OpenCV dan Matplotlib;
- memahami prinsip dasar kernel dan konvolusi pada citra;
- menerapkan filter rata-rata dan Gaussian secara konseptual;
- memahami dampak operasi erosi dan dilasi terhadap bentuk objek;
- melakukan segmentasi warna pada ruang warna HSV;
- menerapkan operasi morfologi opening untuk mengurangi noise;
- mengambil dan memproses frame dari webcam secara real-time.

## Persyaratan Sistem

- Python 3.x
- NumPy
- Matplotlib
- OpenCV (`opencv-python`)
- scikit-image
- Webcam untuk bagian real-time pada Praktikum 5
- File citra pendukung:
  - `noise_image.jpg` untuk Praktikum 3;
  - `struktur.jpg` untuk Praktikum 4;
  - `kucing.jpeg` untuk Praktikum 5.

Install library yang diperlukan dengan perintah:

```bash
pip install numpy matplotlib opencv-python scikit-image
```

## Cara Menjalankan

Jalankan setiap praktikum dari folder project:

```bash
python praktikum1.py
python praktikum2.py
python praktikum3.py
python praktikum4.py
python praktikum5.py
```

Pada sebagian sistem, gunakan `python3` sebagai pengganti `python`.

Praktikum 1 menerima input melalui terminal. Praktikum 2–5 menampilkan jendela grafik atau citra sehingga sebaiknya dijalankan pada komputer dengan dukungan GUI. Jika digunakan di Google Colab, upload aset citra ke Google Drive dan sesuaikan path yang digunakan oleh script.

## Praktikum 1 — Dasar Pemrograman Python

File: [`praktikum1.py`](./praktikum1.py)

Praktikum pertama memperkenalkan elemen dasar Python melalui beberapa latihan:

1. Menampilkan nama, umur, dan hobi menggunakan `print()`.
2. Menggabungkan string menggunakan operator `+` dan pemisah koma.
3. Membaca nama depan dan nama belakang dengan `input()`.
4. Mengubah format nama menggunakan `.upper()`, `.capitalize()`, dan `.lower()`.
5. Mengonversi input angka menjadi `float` dan menghitung penjumlahan, pengurangan, perkalian, serta pembagian.
6. Menyimpan lima nama ke dalam list menggunakan perulangan `for`.
7. Menggunakan perulangan `while` untuk mencetak pesan sesuai jumlah yang dimasukkan.
8. Membuat fungsi `greet_user()`, `calculate_area()`, dan `is_even()`.

Materi inti yang dipelajari adalah variabel, string, input/output, konversi tipe data, list, perulangan, percabangan, fungsi, dan modul bawaan `math`.

Catatan: input angka harus valid dan angka kedua pada operasi pembagian tidak boleh bernilai `0`.

## Praktikum 2 — Visualisasi Data

File: [`praktikum2.py`](./praktikum2.py)

Praktikum kedua menggunakan NumPy dan Matplotlib untuk menghasilkan berbagai jenis grafik. Data contoh yang digunakan adalah jumlah pengguna beberapa bahasa pemrograman:

```python
langs = ['C', 'C++', 'Java', 'Python', 'PHP']
students = [23, 17, 35, 29, 12]
```

Visualisasi yang dibuat meliputi:

- grafik garis fungsi `1 + cos(2πt)` dengan warna merah dan garis putus-putus;
<img width="576" height="455" alt="image" src="https://github.com/user-attachments/assets/f545567e-cfc7-468e-a5b6-919a2dfd47a5" />

- grafik garis fungsi `1 + sin(2πt)` dengan garis bantu pada sumbu tertentu;

<img width="1010" height="547" alt="image" src="https://github.com/user-attachments/assets/b7e405a2-b6cf-4c3f-af9d-066d433cee04" />

- diagram batang horizontal sederhana;
<img width="872" height="448" alt="image" src="https://github.com/user-attachments/assets/63041e9a-1a68-4a18-ae3c-0860ce2bf369" />

- diagram batang berwarna dengan label nilai pada setiap batang;
<img width="877" height="470" alt="image" src="https://github.com/user-attachments/assets/dc6035b7-bdd1-43e9-b3e2-99612ec4a786" />

- diagram pie dengan persentase;
<img width="411" height="427" alt="image" src="https://github.com/user-attachments/assets/be510afa-60fa-4243-a7d0-e3a360b30df3" />

- diagram pie dengan efek `explode` dan bayangan;
<img width="411" height="405" alt="image" src="https://github.com/user-attachments/assets/3bda1244-4790-4b64-bca7-ea2044001f94" />

- subplot fungsi cosinus teredam, sinus, dan eksponensial;
<img width="1189" height="590" alt="image" src="https://github.com/user-attachments/assets/1526f303-8ab1-4faf-9c8b-3cd097807de0" />

- kombinasi tiga subplot berupa pie chart, pie chart dengan `explode`, dan bar chart.
<img width="989" height="1475" alt="image" src="https://github.com/user-attachments/assets/dbdffddd-8fa3-4693-acfd-6beeb86f4f65" />

Materi inti yang dipelajari adalah pembuatan array dengan `np.arange()` dan `np.linspace()`, konfigurasi ukuran figure, judul, label sumbu, grid, warna, gaya garis, anotasi, subplot, dan `plt.tight_layout()`.

## Praktikum 3 — Konvolusi dan Filtering Citra

File: [`praktikum3.py`](./praktikum3.py)

Praktikum ketiga memperkenalkan proses konvolusi citra secara manual. Alur yang dimaksudkan adalah:

1. Menghubungkan Google Drive pada lingkungan Google Colab.
2. Membaca `noise_image.jpg` menggunakan `cv2.imread()`.
3. Menampilkan citra input.
4. Mengubah citra berwarna menjadi grayscale.
5. Membuat fungsi `conv(X, F)` untuk menggeser kernel pada citra dan menghitung jumlah perkalian elemen per elemen.
6. Menerapkan kernel mean berukuran `3 × 3` untuk proses smoothing atau pengurangan noise.
7. Menyiapkan kernel Gaussian berukuran `5 × 5` untuk menghasilkan penghalusan yang lebih terarah.
8. Menampilkan hasil filter dalam skala abu-abu.
<img width="404" height="405" alt="image" src="https://github.com/user-attachments/assets/0f90d245-b984-43dc-935d-cfa059cdba10" />

Secara konsep, konvolusi menghitung nilai piksel keluaran dari lingkungan piksel di sekitarnya berdasarkan bobot kernel. Kernel mean memberikan bobot yang sama, sedangkan kernel Gaussian memberikan bobot lebih besar pada area pusat.

### Catatan implementasi

Script memerlukan `noise_image.jpg` dan awalnya ditujukan untuk Google Colab. Sebelum digunakan sebagai script lokal, bagian mount Google Drive dan path `/content/drive` perlu disesuaikan. Script juga perlu diperiksa kembali pada bagian kernel Gaussian dan posisi `return` pada fungsi konvolusi agar seluruh piksel dapat diproses dengan benar.

## Praktikum 4 — Erosi dan Dilasi

File: [`praktikum4.py`](./praktikum4.py)

Praktikum keempat membahas operasi morfologi dasar menggunakan OpenCV. Program:

1. Membaca `struktur.jpg` dalam mode grayscale.
2. Membuat structuring element atau kernel berukuran `5 × 5`.
3. Menerapkan erosi dengan `cv2.erode()`.
4. Menerapkan dilasi dengan `cv2.dilate()`.
5. Menampilkan citra input, citra hasil erosi, dan citra hasil dilasi.
6. Menampilkan histogram intensitas untuk setiap citra.
<img width="1606" height="1606" alt="image" src="https://github.com/user-attachments/assets/80ed913c-01e0-4d60-9c78-9168a566362d" />


### Konsep operasi

- **Erosi** mengurangi area objek terang dan dapat membantu menghilangkan detail kecil atau noise.
- **Dilasi** memperbesar area objek terang dan dapat membantu menghubungkan bagian objek yang terputus.
- **Kernel** menentukan lingkungan piksel yang digunakan dalam operasi morfologi.
- **Histogram** menunjukkan distribusi intensitas piksel pada citra.

File `struktur.jpg` harus berada pada working directory saat script dijalankan, atau path pada `cv2.imread()` harus diubah sesuai lokasi file sebenarnya.

## Praktikum 5 — Opening, Segmentasi HSV, dan Webcam

File: [`praktikum5.py`](./praktikum5.py)

Praktikum kelima menggabungkan segmentasi warna dan operasi morfologi opening. Tahap pemrosesannya adalah:

1. Membaca `kucing.jpeg` menggunakan scikit-image.
<img width="552" height="400" alt="image" src="https://github.com/user-attachments/assets/54198d47-3e70-47d3-822b-5971cae75fa5" />

2. Mengubah citra ke ruang warna HSV dengan `cv2.cvtColor()`.
<img width="986" height="366" alt="image" src="https://github.com/user-attachments/assets/fc84a016-9425-4ad4-8950-2b64ea51d504" />

3. Menentukan rentang warna biru melalui dua batas array HSV.
4. Membuat mask menggunakan `cv2.inRange()`.
5. Menghasilkan citra hasil segmentasi menggunakan `cv2.bitwise_and()`.
6. Membuat kernel berukuran `5 × 5`.
7. Menerapkan opening dengan `cv2.morphologyEx(..., cv2.MORPH_OPEN, kernel)`.
8. Menampilkan mask awal dan hasil opening.
9. Membuka webcam, melakukan segmentasi warna pada setiap frame, dan menampilkan jendela `Mask` serta `Opening` secara real-time.

### Konsep operasi opening

Opening merupakan operasi morfologi yang menjalankan erosi kemudian dilasi. Operasi ini berguna untuk mengurangi noise kecil dan mempertahankan bentuk objek utama. Pada script ini, opening diterapkan setelah mask warna biru dibuat.

### Kontrol webcam

Program membaca webcam melalui `cv2.VideoCapture(0)`. Tekan tombol `a` pada jendela video untuk menghentikan loop, kemudian program akan menutup jendela dan melepaskan perangkat webcam.

File `kucing.jpeg` harus tersedia sebelum bagian pemrosesan citra dijalankan. Webcam juga harus dapat diakses oleh Python dan tidak sedang digunakan aplikasi lain.

## Struktur Project

```text
DetectionImage/
├── README.md
├── praktikum1.py
├── praktikum2.py
├── praktikum3.py
├── praktikum4.py
└── praktikum5.py
```

Aset citra untuk Praktikum 3–5 tidak tersedia di repository ini berdasarkan struktur folder saat dokumentasi dibuat. Letakkan aset tersebut di folder yang sesuai atau ubah path pada masing-masing script.

## Troubleshooting

### Modul tidak ditemukan

Pastikan dependency telah dipasang pada interpreter Python yang digunakan:

```bash
pip install numpy matplotlib opencv-python scikit-image
```

### Citra tidak dapat dibaca

Periksa nama file, ekstensi, dan lokasi file. `cv2.imread()` dapat mengembalikan nilai kosong apabila path tidak benar.

### Grafik atau jendela OpenCV tidak muncul

Jalankan script pada lingkungan desktop yang mendukung GUI. Untuk Google Colab, gunakan output inline dan sesuaikan bagian yang menggunakan webcam karena akses webcam Colab berbeda dari Python lokal.

### Webcam tidak terbuka

Pastikan kamera tersedia, izin akses telah diberikan, dan indeks kamera pada `cv2.VideoCapture(0)` sesuai dengan perangkat yang digunakan.

## Lisensi dan Status Project

Project ini merupakan kumpulan bahan praktikum untuk pembelajaran pemrograman Python, visualisasi data, dan pengolahan citra. Script bersifat edukasional dan dapat dikembangkan lebih lanjut untuk memperbaiki validasi input, kompatibilitas lokal, pengelolaan path, serta kualitas hasil pemrosesan citra.
