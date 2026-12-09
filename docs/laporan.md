LAPORAN AKHIR TUGAS BESAR INDIVIDU
SISTEM PRIORITAS TUGAS DAN BELAJAR BERBASIS TERMINAL
Disusun oleh: fathir muhammad fauzi
Program Studi Mekatronika dan Kecerdasan Buatan
Mata Kuliah Algoritma dan Pemrograman C - Universitas Pendidikan Indonesia Kampus Purwakarta

BAB I. PENDAHULUAN DAN ANALISIS MASALAH
1.1 Latar Belakang dan Bukti Pemahaman Pengguna (Empathize)
Mahasiswa yang menjalani perkuliahan dengan beberapa mata kuliah secara bersamaan
sering menghadapi kesulitan menentukan urutan pengerjaan tugas dan bahan belajar yang paling
mendesak. Berdasarkan pengalaman pribadi serta pengamatan singkat terhadap sesama mahasiswa,
tugas atau materi dengan tenggat waktu dekat sering terlambat dikerjakan karena tidak ada
penilaian prioritas yang terstruktur, sementara topik yang sulit sering tertunda.

Kondisi tersebut menimbulkan dua risiko utama: tenggat tugas terlewat atau persiapan ujian
menjadi terburu-buru karena materi menumpuk. Untuk menjawab masalah ini, saya merancang
aplikasi berbasis terminal menggunakan bahasa C yang membantu pengguna mencatat tugas dan
materi belajar, menghitung skor prioritas, mengurutkan item berdasarkan kriteria tertentu,
serta mencari tugas atau materi dengan cepat.

1.2 Tujuan dan Batasan Sistem
Program ini dibangun untuk memenuhi capaian pembelajaran mata kuliah Algoritma dan
Pemrograman C dengan batasan teknis sebagai berikut:
- Menggunakan tipe data bentukan struct Tugas dan struct Materi serta larik statis
  berkapasitas maksimal 20 elemen per daftar tanpa menggunakan typedef maupun makro #define.
- Mengelola 5 mata kuliah pada menu belajar (Alpro, Mattek, PAI, PP, dan Ranglis) serta
  satu daftar tugas gabungan.
- Menghitung skor prioritas dengan rumus skor = tingkatKesulitan + (7 - hari) dan
  mengelompokkan prioritas menjadi Prioritas Utama (skor >= 8), Sedang (skor 5-7),
  dan Santai (skor < 5).
- Menerapkan algoritma Bubble Sort untuk pengurutan dan Linear Search berbasis strstr()
  untuk pencarian yang ditulis secara mandiri.

BAB II. RANCANGAN STRUKTUR DATA DAN ALGORITMA
2.1 Struktur Data dan Pembagian Fungsi
Setiap catatan tugas direpresentasikan ke dalam struct Tugas yang memuat empat atribut:
judul[100], tingkatKesulitan, dl, dan skor. Setiap catatan materi direpresentasikan ke dalam
struct Materi yang memuat empat atribut: topik[100], tingkatKesulitan, sisaHariUjian, dan
skor. Seluruh data disimpan dalam larik statis berkapasitas 20 elemen dengan penghitung
jumlah masing-masing.

struct Tugas {
    char judul[100];
    int tingkatKesulitan;
    int dl;
    int skor;
};

struct Materi {
    char topik[100];
    int tingkatKesulitan;
    int sisaHariUjian;
    int skor;
};

Alur kerja program dipecah ke dalam fungsi-fungsi mandiri di luar main() beserta prototipe
di bagian atas berkas: muatDataAwalTugas, muatAwalAlpro, muatAwalMattek, muatAwalPai,
muatAwalPp, muatAwalRanglis, bersihkanBuffer, hitungSkor, tambahSatuTugas,
tampilkanSemuaTugas, urutkanTugas, cariTugas, tambahSatuMateri, tampilkanSemuaMateri,
urutkanMateri, cariMateri, tampilkanRekapPrioritas, dan tampilkanRekapMateri.

2.2 Algoritma Bubble Sort dan Linear Search
Pada fungsi urutkanTugas dan urutkanMateri, algoritma Bubble Sort menggunakan perulangan
bersarang untuk membandingkan pasangan elemen bersebelahan lalu menukarnya sesuai mode
yang dipilih pengguna: mode 1 (skor besar ke kecil), mode 2 (tingkat kesulitan besar ke
kecil), atau mode 3 (deadline/sisa hari kecil ke besar).

Pada fungsi cariTugas dan cariMateri, algoritma Linear Search menelusuri elemen larik
secara berurutan dari indeks ke-0 hingga jumlah - 1 menggunakan pencocokan substring
strstr(...) != NULL, lalu menampilkan item yang cocok beserta label prioritas dan total
hasil temuannya.

BAB III. IMPLEMENTASI DAN RINGKASAN PENGUJIAN
Seluruh kode sumber diimplementasikan pada berkas main.c dan dikompilasi menggunakan GCC di
Visual Studio Code. Untuk mencegah kesalahan pembacaan antrean masukan terminal (stdin buffer)
setelah perintah scanf, program menggunakan fungsi bersihkanBuffer() berbasis getchar()
pada setiap tahap pembacaan input serta validasi angka, rentang tingkat kesulitan (1-5), dan
hari (>= 0) agar program tetap aman saat menerima masukan tidak valid.

Tabel 1. Ringkasan Hasil Pengujian Fungsional Program
```
No. | Aspek yang Diuji             | Ringkasan Hasil Pengujian                                 | Status
1   | Pemuatan Data Awal & Rekap   | Data awal tugas (5 item) dan materi 5 mata kuliah tampil  | Berhasil
    |                              | beserta rata-rata skor, kategori prioritas, dan jumlah   |
    |                              | item mendesak (<= 2 hari).                                |
2   | Tambah Data & Batas Kapasitas| Penambahan tugas dan materi baru tersimpan sesuai batas  | Berhasil
    |                              | maksimal 20 elemen per daftar dengan pesan saat penuh.   |
3   | Pengurutan Bubble Sort       | Urutan tugas dan materi berubah sesuai mode 1, 2, atau 3 | Berhasil
    |                              | dan ditampilkan kembali beserta rekap prioritas.         |
4   | Pencarian Linear Search      | Pencarian kata kunci pada tugas maupun materi mata       | Berhasil
    |                              | kuliah menampilkan item yang cocok atau pesan kosong jika |
    |                              | tidak ditemukan.                                         |
5   | Validasi Masukan Salah       | Input huruf, angka negatif, atau kesulitan di luar 1-5   | Berhasil
    |                              | ditolak dengan aman tanpa perulangan tak terbatas.       |
```
BAB IV. BATASAN PROGRAM DAN SARAN PENGEMBANGAN
Program yang telah dikembangkan memiliki beberapa batasan yang dapat menjadi acuan
perbaikan pada pengembangan berikutnya:
1. Penyimpanan Sementara (Volatile Memory): Seluruh data tugas dan materi masih disimpan di
   memori RAM sehingga perubahan data baru akan hilang saat program ditutup. Pengembangan
   selanjutnya dapat menambahkan operasi berkas (fopen, fprintf, fscanf) agar data tersimpan
   permanen.
2. Tenggat Statis dan Rumus Skor Sederhana: Nilai deadline dan sisa hari tidak berkurang
   otomatis saat berganti hari, dan rumus skor belum memperhitungkan bobot tambahan.
3. Pencarian Bersifat Case-Sensitive dan Belum Ada Fitur Edit/Hapus: Pencarian dengan
   strstr() membedakan huruf besar dan kecil, serta program belum memiliki fitur mengubah
   atau menghapus item yang sudah tersimpan
