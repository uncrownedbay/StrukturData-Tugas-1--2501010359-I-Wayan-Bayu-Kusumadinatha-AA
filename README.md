# StrukturData-Tugas-1--2501010359-I-Wayan-Bayu-Kusumadinatha-AA

### 1. Penjelasan Logika Program
Program ini dirancang dengan alur **Input -> Processing -> Output -> Visualization**.

* **Input Handling:** Menggunakan `while True` dan `try-except` untuk memastikan data yang dimasukkan adalah angka (*float*) dan berada dalam rentang valid (0-100). Ini mencegah program *crash* akibat kesalahan manusia (*human error*).
* **Struktur Data:** Menggunakan **List** di Python. List di Python diimplementasikan sebagai *dynamic array*, yang sangat efisien untuk penyimpanan data berurutan dan iterasi linear.
* **Kriteria Kelulusan:** Menggunakan teknik *List Comprehension* `[n for n in nilai if n >= 60]`. Logika ini lebih "Pythonic" dan efisien dibandingkan *loop* tradisional karena dioptimalkan di tingkat C (bahasa dasar Python).

---

### 2. Analisis Kompleksitas Algoritma
Dalam ilmu komputer, kita menggunakan Notasi **Big O** untuk mengukur efisiensi kode.

#### **A. Kompleksitas $O(n)$ — Linear Time**
Hampir seluruh operasi utama dalam sistem ini memiliki kompleksitas $O(n)$, di mana $n$ adalah jumlah mahasiswa (dalam kasus ini $n = 10$).

* **Mencari Nilai Tertinggi/Terendah (`max()`/`min()`):** * **Alasan:** Komputer tidak tahu nilai mana yang terbesar sebelum ia memeriksa **setiap** elemen dalam array satu per satu. Jika ada 10 data, ia melakukan 10 pengecekan. Jika ada 1 juta data, ia melakukan 1 juta pengecekan.
* **Menghitung Rata-rata (`sum()`):** * **Alasan:** Untuk menjumlahkan, setiap elemen harus diakses satu kali.
* **Menghitung Kelulusan:** * **Alasan:** Program harus memeriksa satu per satu apakah setiap nilai memenuhi syarat $\ge 60$.



#### **B. Kompleksitas $O(1)$ — Constant Time**
Operasi $O(1)$ adalah operasi yang kecepatannya **tetap sama**, tidak peduli apakah kita punya 10 mahasiswa atau 10 juta mahasiswa.

* **Mengambil Nilai Pertama (`nilai_mahasiswa[0]`):** * **Alasan:** Karena array/list memiliki indeks, komputer bisa langsung melompat ke alamat memori elemen tersebut tanpa melihat elemen lainnya.
* **Menghitung Panjang Array (`len()`):** * **Alasan:** Di Python, objek list menyimpan informasi ukurannya di dalam atribut internal. Jadi, `len()` tidak menghitung ulang isi list, melainkan hanya mengambil nilai yang sudah tercatat.
* **Operasi Aritmatika Sederhana:** * **Alasan:** Pembagian total nilai dengan jumlah mahasiswa ($\text{rata-rata} = \frac{\text{total}}{n}$) dilakukan dalam satu langkah eksekusi CPU.

---

### 3. Alasan Logis Pemilihan Metode
Mengapa menggunakan Array (List) dan Matplotlib?

1.  **Efisiensi Memori:** Array menyimpan data secara berdekatan di memori, sehingga proses iterasi (seperti saat menghitung rata-rata) menjadi sangat cepat bagi prosesor.
2.  **Skalabilitas:** Meskipun saat ini kamu hanya meminta 10 nilai, logika $O(n)$ memastikan bahwa jika besok kamu memasukkan 1.000 nilai, program tetap berjalan stabil secara linear.
3.  **Visualisasi Data:** Grafik batang (*Bar Chart*) digunakan untuk data ekstrem (tertinggi/terendah) karena memudahkan mata membandingkan perbedaan nilai secara vertikal. Sementara grafik lingkaran (*Pie Chart*) digunakan untuk data kelulusan karena sangat efektif dalam menunjukkan proporsi/persentase terhadap keseluruhan (100%).

### 4. Screenshot Hasil Eksekusi

<img width="956" height="599" alt="Screenshot 2026-04-10 142100" src="https://github.com/user-attachments/assets/03a844bb-71ce-47e6-9a6d-7689c4e07fb7" />
<img width="959" height="596" alt="Screenshot 2026-04-10 142005" src="https://github.com/user-attachments/assets/470f4a8f-e25a-410c-8949-1d0a39b985c5" />

