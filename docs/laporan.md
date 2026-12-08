# LAPORAN AKHIR TUGAS BESAR INDIVIDU
## SISTEM PRIORITAS TUGAS DAN BELAJAR BERBASIS TERMINAL
**Mata Kuliah Algoritma dan Pemrograman C**

---

## BAB I. PENDAHULUAN DAN ANALISIS MASALAH

### 1.1 Latar Belakang dan Bukti Pemahaman Pengguna (Empathize)
Mahasiswa sering menghadapi tumpukan tugas kuliah dan materi ujian yang datang bersamaan dari berbagai mata kuliah. Tanpa sistem penilaian prioritas yang jelas, pekerjaan atau topik belajar dengan tingkat kesulitan tinggi dan tenggat waktu yang semakin dekat mudah tertunda, sementara pekerjaan yang lebih ringan justru dikerjakan terlebih dahulu[cite: 12].

Berdasarkan pengalaman pribadi serta pengamatan terhadap aktivitas belajar sehari-hari, kebutuhan utama mahasiswa bukan sekadar mencatat daftar tugas dan materi, melainkan mengetahui mana yang paling mendesak dan sulit untuk diprioritaskan terlebih dahulu, serta memisahkan catatan materi belajar per mata kuliah agar tidak tercampur. Untuk menjawab kebutuhan tersebut, dirancang aplikasi berbasis terminal menggunakan bahasa C yang membantu pengguna mengelola prioritas tugas, mengatur materi belajar pada lima mata kuliah, mengurutkan item berdasarkan prioritas atau tenggat waktu, mencari data tertentu, serta melihat rekapitulasi prioritas[cite: 12].

### 1.2 Tujuan dan Batasan Sistem
Program ini dibangun untuk memenuhi capaian pembelajaran mata kuliah Algoritma dan Pemrograman C dengan ketentuan dan batasan teknis sebagai berikut:
* Menggunakan tipe data bentukan `struct Tugas` dan `struct Materi` serta larik statis berkapasitas maksimal `20` data per daftar atau mata kuliah tanpa menggunakan `typedef` maupun `#define`
* Menghitung skor prioritas menggunakan rumus `skor = tingkatKesulitan + (7 - hari)` dan mengelompokkan label prioritas menjadi **Prioritas Utama** (`skor >= 8`), **Sedang** (`skor 5` sampai `7`), dan **Santai** (`skor < 5`), dilengkapi rekapitulasi rata-rata skor dan jumlah data mendesak (`hari <= 2`)
* Menyediakan menu **TUGAS** dan menu **BELAJAR** dengan lima mata kuliah terpisah (**Alpro**, **Mattek**, **PAI**, **PP**, dan **Ranglis**) masing-masing menggunakan larik terpisah
* Menerapkan algoritma pengurutan **Bubble Sort** dan algoritma pencarian **Linear Search** yang disusun secara mandiri menggunakan percabangan dan perulangan
* Menerapkan validasi masukan angka dan fungsi `bersihkanBuffer` berbasis `getchar()` agar masukan non-angka tidak memicu perulangan tak terbatas[cite: 12]

---

## BAB II. RANCANGAN STRUKTUR DATA DAN ALGORITMA

### 2.1 Struktur Data dan Pembagian Fungsi
Data tugas direpresentasikan dalam `struct Tugas` yang memuat empat atribut: `judul[100]`, `tingkatKesulitan`, `dl`, dan `skor`[cite: 12]. Data materi belajar direpresentasikan dalam `struct Materi` yang memuat empat atribut: `topik[100]`, `tingkatKesulitan`, `sisaHariUjian`, dan `skor`[cite: 12].

Di dalam `main()`, disediakan satu larik `struct Tugas semuaTugas[20]` (dengan `jumlahTugas`) serta lima larik terpisah untuk tiap mata kuliah: `materiAlpro[20]`, `materiMattek[20]`, `materiPai[20]`, `materiPp[20]`, dan `materiRanglis[20]` beserta penghitung jumlah masing-masing[cite: 12].

Seluruh proses dipecah ke dalam fungsi-fungsi terpisah dengan prototipe fungsi di bagian atas dan `main()` ditempatkan di bagian paling atas sebelum definisi fungsi-fungsi pendukungnya:
* **Pemuatan data awal:** `muatDataAwalTugas`, `muatAwalAlpro`, `muatAwalMattek`, `muatAwalPai`, `muatAwalPp`, dan `muatAwalRanglis`
* **Utilitas dan perhitungan:** `hitungSkor` dan `bersihkanBuffer`
* **Operasi tugas:** `tambahSatuTugas`, `tampilkanSemuaTugas`, `urutkanTugas`, `cariTugasLinear`, `cariDanTampilkanTugas`, dan `tampilkanRekapPrioritas`
* **Operasi materi per mata kuliah:** `tambahSatuMateri`, `tampilkanSemuaMateri`, `urutkanMateri`, `cariMateriLinear`, `cariDanTampilkanMateri`, dan `tampilkanRekapMateri`[cite: 12]

### 2.2 Algoritma Bubble Sort dan Linear Search
Pada fungsi `urutkanTugas` dan `urutkanMateri`, algoritma **Bubble Sort** membandingkan pasangan elemen yang bersebelahan (`j` dan `j + 1`) dan menukarnya jika tidak sesuai urutan yang dipilih pengguna[cite: 12]:
1. Mode `1` (**Skor besar ke kecil**): menukar jika skor elemen `j` lebih kecil dari elemen `j + 1`.
2. Mode `2` (**Tingkat kesulitan besar ke kecil**): menukar jika tingkat kesulitan elemen `j` lebih kecil dari elemen `j + 1`.
3. Mode `3` (**Deadline / sisa hari kecil ke besar**): menukar jika hari elemen `j` lebih besar dari elemen `j + 1` sehingga tenggat terdekat tampil di awal.

Pada fungsi `cariTugasLinear` / `cariDanTampilkanTugas` dan `cariMateriLinear` / `cariDanTampilkanMateri`, algoritma **Linear Search** menelusuri elemen larik secara berurutan dari indeks `0` hingga `jumlah - 1` dan memeriksa kecocokan kata kunci menggunakan `strstr()` untuk menampilkan seluruh item yang relevan beserta jumlah kecocokannya[cite: 12].

---

## BAB III. IMPLEMENTASI DAN RINGKASAN PENGUJIAN

Seluruh kode sumber ditulis dalam bahasa C dan dikompilasi menggunakan GCC (MinGW) melalui terminal pada Visual Studio Code[cite: 12]. Untuk mencegah sisa karakter di *input buffer* (`stdin`) mengganggu pembacaan berikutnya setelah `scanf()`, fungsi `bersihkanBuffer()` membaca karakter menggunakan `getchar()` sampai menemukan karakter baris baru (`'\n'`) atau `EOF`, dipadukan dengan pemeriksaan nilai balik `scanf("%d", ...) != 1` serta pengecekan rentang nilai input[cite: 12].

Tabel 1. Ringkasan Hasil Pengujian Fungsional Program

| No. | Aspek yang Diuji | Ringkasan Hasil Pengujian | Status |
| --- | --- | --- | --- |
| 1 | Muat Data Awal & Tambah Tugas | 5 data awal tugas tampil lengkap dengan skor, label prioritas, dan rekap; penambahan tugas baru tersimpan dengan perhitungan skor akurat | Berhasil |
| 2 | Menu BELAJAR & 5 Larik Mata Kuliah | Kelima mata kuliah (Alpro, Mattek, PAI, PP, Ranglis) berjalan dengan larik terpisah dan penambahan materi hanya memengaruhi mata kuliah aktif | Berhasil |
| 3 | Pengurutan Bubble Sort | Urutan tugas dan materi berubah sesuai mode skor, tingkat kesulitan, atau sisa hari/deadline yang dipilih, disertai tampilan rekap | Berhasil |
| 4 | Pencarian Linear Search | Kata kunci yang cocok menampilkan detail item dan total kecocokan, sedangkan kata kunci yang tidak ada menampilkan pesan tidak ditemukan | Berhasil |
| 5 | Validasi Masukan & Kapasitas 20 Data | Masukan huruf, nilai di luar rentang, dan penambahan saat kapasitas mencapai 20 ditolak dengan aman tanpa perulangan tak terbatas | Berhasil |[cite: 12]

---

## BAB IV. BATASAN PROGRAM DAN SARAN PENGEMBANGAN

Program yang telah dikembangkan memiliki beberapa batasan sebagai berikut:
1. **Deadline atau Sisa Hari Tidak Berubah Otomatis Saat Berganti Hari:** Nilai `dl` pada tugas dan `sisaHariUjian` pada materi bersifat statis sejak diinput atau dimuat di awal, sehingga tidak berkurang otomatis ketika berganti hari kecuali pengguna menyesuaikan input atau mengurutkan ulang sesuai kondisi terkini.
2. **Belum Mendukung Fitur Merangkum dan Membuatkan Soal:** Program berfokus pada pengelolaan prioritas, perhitungan skor, pengurutan, pencarian, dan rekapitulasi tugas serta materi belajar, sehingga belum menyediakan fitur pembuatan rangkuman materi maupun pembuatan soal latihan.
3. **Penyimpanan Sementara di Memori (*Volatile Memory*):** Seluruh data tugas dan materi lima mata kuliah disimpan di memori selama program berjalan, sehingga data baru akan kembali ke kondisi awal saat program ditutup.
4. **Kapasitas Statis Maksimal 20 Data per Daftar atau Mata Kuliah:** Setiap larik menggunakan ukuran statis `20` elemen tanpa `typedef` maupun `#define`, sehingga tidak dapat menampung lebih dari 20 item per daftar atau mata kuliah.
5. **Rumus Skor Sederhana (`7 - hari`):** Perhitungan skor menggunakan `tingkatKesulitan + (7 - hari)` yang bergantung pada skala kesulitan `1–5` dan menghasilkan pengurang negatif jika sisa hari lebih besar dari `7`.
6. **Pencarian Bersifat *Case-Sensitive* dan Belum Ada Fitur Ubah/Hapus Item:** Pencarian *Linear Search* membedakan huruf kapital dan huruf kecil (*case-sensitive*), serta belum tersedia fitur mengedit atau menghapus item yang sudah tersimpan[cite: 12].

### Saran Pengembangan Berikutnya
* Menambahkan penyimpanan ke berkas (`fopen`, `fprintf`, `fscanf`) agar data tugas dan materi tersimpan permanen
* Menambahkan fitur ubah/hapus data serta perhitungan selisih hari berbasis tanggal kalender atau waktu sistem
* Mengembangkan modul tambahan bila di kemudian hari ingin menambahkan fitur rangkuman materi atau bank soal latihan