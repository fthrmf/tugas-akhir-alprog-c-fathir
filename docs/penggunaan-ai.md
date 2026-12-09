# PERNYATAAN PENGGUNAAN KECERDASAN BUATAN (AI)
## SISTEM PRIORITAS TUGAS DAN BELAJAR BERBASIS TERMINAL

Disusun oleh: fathir muhammad fauzi
Program Studi Mekatronika dan Kecerdasan Buatan  
Mata Kuliah Algoritma dan Pemrograman C - Universitas Pendidikan Indonesia Kampus Purwakarta

---

### 4.1 Pernyataan Penggunaan AI
Sebagai bentuk kejujuran akademik dalam penyusunan tugas akhir mata kuliah Algoritma dan Pemrograman C, saya menyampaikan pernyataan penggunaan alat bantu kecerdasan buatan (AI) sebagai berikut:

"Saya menggunakan AI dalam tugas ini. Bantuan yang saya peroleh adalah **membantu mempelajari materi** (seperti alur *Bubble Sort*, *Linear Search* berbasis `strstr()`, serta pembersihan *buffer* masukan dengan `getchar()`), **brainstorming ide** (merancang struktur menu tugas dan lima mata kuliah serta rumus skor prioritas), **membereskan eror** (memperbaiki masalah *buffer* masukan, menyelaraskan prototipe fungsi, dan menghubungkan fitur pencarian ke menu), serta **memberi revisi** (merapikan dokumentasi, menyelaraskan laporan dengan kode program, dan memperbaiki format tabel); bagian yang terpengaruh adalah tata letak dokumen pendukung, penanganan validasi masukan, dan kelengkapan fitur pencarian pada `main.c`; kontribusi saya adalah menentukan masalah nyata berdasarkan pengalaman kuliah, menetapkan aturan pengelompokan prioritas dan batas kapasitas larik statis tanpa `typedef` maupun `#define`, menulis serta menyesuaikan kode sumber di Visual Studio Code, dan menjalankan pengujian program; dan cara saya memeriksa hasilnya adalah dengan mengompilasi ulang kode menggunakan GCC di terminal serta menguji langsung setiap menu dengan berbagai skenario masukan valid maupun tidak valid."

---

### 4.2 Ringkasan Interaksi Paling Berpengaruh

| No. | Peran AI & Topik Interaksi | Keputusan & Penyesuaian Mandiri | Cara Pemeriksaan Hasil |
| --- | --- | --- | --- |
| 1 | **Brainstorming Ide & Mempelajari Materi:** Mendiskusikan rancangan alur menu tugas dan lima mata kuliah (`Alpro`, `Mattek`, `PAI`, `PP`, `Ranglis`), rumus skor prioritas, serta logika *Bubble Sort* dan *Linear Search* (`strstr()`). | Menetapkan aturan tanpa `typedef` dan `#define`, membatasi kapasitas larik statis maksimal 20 elemen per daftar, serta menyesuaikan penamaan fungsi dan variabel agar sesuai gaya penulisan sendiri. | Memeriksa alur setiap fungsi terhadap batasan tugas dan menguji langsung menu tugas serta belajar di terminal. |
| 2 | **Membereskan Eror:** Menelusuri gangguan pembacaan masukan terminal setelah `scanf`, melengkapi prototipe fungsi yang belum terdaftar, dan menghubungkan fungsi pencarian ke opsi menu di `main()`. | Menggunakan pembersihan *buffer* berbasis `getchar()` (`bersihkanBuffer()`), menjaga posisi `main()` tetap di atas, dan membedakan fungsi tampilan daftar (`tampilkanSemuaMateri`) dari fungsi pencarian. | Mengompilasi ulang berkas `main.c` menggunakan GCC dan menguji masukan huruf, angka negatif, rentang nilai, serta kata kunci pencarian. |
| 3 | **Memberi Revisi:** Merapikan berkas dokumentasi, menyelaraskan isi laporan akhir dengan kode `main.c`, dan memperbaiki format tabel agar terbaca di VS Code. | Meninjau ulang kesesuaian tiap bagian dengan kode program aktual serta menyusun tabel berformat baris tunggal yang kompatibel dengan *preview* Markdown di VS Code. | Membaca ulang seluruh dokumen dan membuka berkas di VS Code untuk memastikan teks serta tabel tampil rapi. |
