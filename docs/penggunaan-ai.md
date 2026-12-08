# PERNYATAAN PENGGUNAAN KECERDASAN BUATAN (AI)
# SISTEM PRIORITAS TUGAS DAN BELAJAR BERBASIS TERMINAL
# Mata Kuliah Algoritma dan Pemrograman C

## 4.1 Pernyataan Penggunaan AI
Sebagai bentuk kejujuran akademik dalam penyusunan tugas akhir mata kuliah Algoritma dan
Pemrograman C, saya menyampaikan pernyataan penggunaan alat bantu kecerdasan buatan (AI)
sebagai berikut:
"Saya menggunakan AI dalam tugas ini. Bantuan yang saya peroleh adalah brainstorming ide
pengembangan alur prioritas tugas dan belajar, peninjauan logika pembersihan buffer input
menggunakan fungsi getchar pada bahasa C, serta bantuan revisi struktur kode dan dokumen;
bagian yang terpengaruh adalah alur menu dan fungsi pemrosesan pada kode program serta
kelengkapan dokumentasi pendukung; kontribusi saya adalah menentukan kebutuhan prioritas
tugas dan mata kuliah (Alpro, Mattek, PAI, PP, Ranglis), menetapkan aturan perhitungan skor
dan kategori prioritas, menyusun array terpisah per mata kuliah tanpa typedef maupun
#define, menerapkan Bubble Sort dan Linear Search, memperbaiki serta menyusun ulang
kode di Visual Studio Code, dan menjalankan skenario pengujian; dan cara saya memeriksa
hasilnya adalah dengan mengompilasi ulang kode menggunakan GCC di terminal serta menguji
langsung setiap menu dan revisi dengan berbagai skenario masukan valid maupun tidak valid."

## 4.2 Ringkasan Tiga Interaksi Paling Berpengaruh
Selama proses pengembangan program dan penyusunan dokumen, terdapat tiga interaksi utama
dengan AI yang paling berpengaruh terhadap hasil pengerjaan sebagaimana dirangkum pada Tabel 1.

### Tabel 1. Ringkasan Interaksi Penggunaan AI dan Pemeriksaan Hasil
No. | Topik Interaksi & Bantuan AI | Keputusan & Penyesuaian Mandiri | Cara Pemeriksaan Hasil
--- | --- | --- | ---
1 | Brainstorming Ide dan Alur Fitur: Mendiskusikan pembagian menu TUGAS dan BELAJAR, alur pemilihan mata kuliah sebelum menambah atau mengulas materi, aturan skor prioritas, serta penambahan pengurutan dan pencarian. | Saya menetapkan penggunaan 5 mata kuliah (Alpro, Mattek, PAI, PP, Ranglis) dengan array terpisah berkapasitas 20, memilih Bubble Sort dan Linear Search, serta menjaga aturan tanpa typedef dan tanpa #define. | Menelusuri alur setiap menu dan sub-menu serta menguji penambahan, pengurutan, pencarian, dan rekap prioritas langsung di terminal.
2 | Fungsi getchar dan Validasi Input Angka: Mendiskusikan cara membersihkan sisa karakter di buffer input menggunakan perulangan getchar sampai '\n' atau EOF agar input non-angka tidak menyebabkan perulangan tak terbatas. | Saya menerapkan pemeriksaan scanf dan fungsi bersihkanBuffer pada pembacaan input angka, menyesuaikan pesan kesalahan dan opsi kembali (1/0), serta menangani kasus bentrok saat kompilasi ulang program. | Mengompilasi ulang menggunakan GCC di terminal VS Code dan menguji masukan huruf, angka di luar rentang, serta pengulangan menu.
3 | Revisi Kode dan Dokumentasi: Meminta revisi perapihan fungsi terpisah dengan main di bagian atas dan prototipe fungsi di atasnya, pembersihan nama fungsi dari kata "contoh", serta penyusunan pseudocode dan dokumen pengujian. | Saya menyesuaikan penamaan dan urutan fungsi sesuai alur pemakaian, melengkapi definisi fungsi yang sempat terlewat saat menggabungkan potongan kode, dan menyelaraskan isi dokumen dengan hasil uji. | Mengompilasi ulang dengan GCC untuk memastikan tidak ada galat sintaksis maupun undefined reference, lalu menjalankan skenario uji di terminal.[cite: 13]