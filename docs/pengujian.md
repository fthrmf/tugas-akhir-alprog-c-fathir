# DOKUMEN PENGUJIAN PERANGKAT LUNAK
SISTEM PRIORITAS TUGAS DAN BELAJAR BERBASIS TERMINAL
Mata Kuliah Algoritma dan Pemrograman C

## 2.1 Tujuan dan Lingkungan Pengujian
Pengujian ini dilakukan menggunakan metode pengujian fungsional (*black-box testing*)
untuk memastikan seluruh fitur utama, perhitungan skor prioritas (`skor = tingkatKesulitan +
(7 - hari)`), pengelompokan label prioritas serta rekapitulasi, algoritma pengurutan
(*Bubble Sort*), algoritma pencarian (*Linear Search*), pengelolaan 5 mata kuliah (`Alpro`,
`Mattek`, `PAI`, `PP`, `Ranglis`) dengan *array* terpisah, serta mekanisme validasi input angka
dan pembersihan *buffer* berjalan sesuai rancangan. Seluruh skenario diuji pada
lingkungan kompilasi GCC (MinGW) melalui *Integrated Terminal* pada Visual Studio Code.

## 2.2 Skenario dan Hasil Pengujian
Disusun tujuh kasus uji (*test cases*) yang mencakup skenario alur normal penambahan dan
tampilan data tugas serta materi, kondisi batas *array* kosong, pencarian data yang
ditemukan maupun tidak ditemukan, pengurutan data berdasarkan skor/kesulitan/hari,
penanganan kesalahan input non-angka dan di luar rentang, serta navigasi menu bertingkat
dan kapasitas penuh sebagaimana disajikan pada Tabel 1.

Tabel 1. Hasil Pengujian Kasus Uji Program Prioritas Tugas dan Belajar

| No. | Skenario / Masukan | Hasil Diharapkan | Hasil Aktual | Status | Catatan |
| --- | --- | --- | --- | --- | --- |
| 1 | Alur normal (muat awal dan tambah tugas): Pilih Menu 1 (`TUGAS`), pilih 1 (`Menambahkan tugas`), masukkan jumlah 1, kesulitan 4, deadline 2, judul `"Tugas Besar Alpro"`. | Menampilkan 5 data awal tugas beserta skor, label prioritas, dan rekap, lalu menambahkan tugas baru sebagai data ke-6 dengan skor terhitung (`4 + (7 - 2) = 9`, `Prioritas Utama`) dan menampilkan daftar beserta rekap terbaru. | 5 data awal tampil lengkap dengan rekapitulasi, tugas `"Tugas Besar Alpro"` tersimpan dengan skor 9 (`Prioritas Utama`), dan daftar serta rekap terbarui tampil sesuai. | Berhasil | Perhitungan skor, label prioritas, dan rekapitulasi berjalan akurat. |
| 2 | Alur normal 5 mata kuliah (`BELAJAR`): Pilih Menu 2 (`BELAJAR`), pilih 1 (`Alpro`), 2 (`Mattek`), 3 (`PAI`), 4 (`PP`), 5 (`Ranglis`), lalu pilih 1 (`Menambahkan materi`) pada salah satu mata kuliah. | Setiap mata kuliah memiliki *array* dan jumlah data terpisah dengan 2 data awal masing-masing, serta materi baru hanya masuk ke *array* mata kuliah yang sedang dipilih. | Kelima mata kuliah terbaca pada *array* terpisah masing-masing dan penambahan materi hanya mengubah daftar serta rekap mata kuliah aktif. | Berhasil | Pemisahan *array* antar mata kuliah berjalan sesuai rancangan. |
| 3 | Pencarian data ditemukan (*Linear Search*): Pada menu `TUGAS` pilih 3 (`Cari tugas`) dengan kata kunci `"Flowchart"`, atau pada menu matkul pilih 3 (`Cari materi`) dengan kata kunci `"Struct"`. | Menampilkan detail item yang cocok dengan kata kunci beserta skor, label prioritas, tingkat kesulitan, sisa hari, dan total data ditemukan. | Item yang mengandung kata kunci ditemukan dan seluruh atribut beserta label prioritas dan jumlah kecocokan ditampilkan dengan tepat. | Berhasil | Pencarian linear dengan pencocokan *substring* berjalan sesuai harapan. |
| 4 | Pencarian data tidak ditemukan: Pilih 3 (`Cari tugas`) atau 3 (`Cari materi`), lalu masukkan kata kunci `"Basis Data"` (yang tidak ada pada daftar). | Menampilkan pesan bahwa data dengan kata kunci tersebut tidak ditemukan tanpa menghentikan program. | Program mencetak pesan tidak ditemukan dan kembali ke alur menu secara normal. | Berhasil | Penanganan kasus `ditemukan == 0` berjalan aman. |
| 5 | Pengurutan data (*Bubble Sort*): Pada menu `TUGAS` pilih 2 (`Mengerjakan tugas-tugas`), lalu pilih urutan 1 (`Skor besar ke kecil`), 2 (`Kesulitan besar ke kecil`), atau 3 (`Deadline kecil ke besar`). | Seluruh elemen *struct* berpindah posisi secara terurut sesuai mode yang dipilih, diikuti tampilan daftar dan rekap prioritas. | Data tugas maupun materi terurut sesuai mode yang dipilih dan rekapitulasi tetap tampil dengan benar. | Berhasil | Pertukaran elemen *struct* pada *Bubble Sort* utuh. |
| 6 | Validasi input tidak sah: Memasukkan huruf `"abc"` pada pilihan menu, jumlah tugas negatif `"-2"`, kesulitan `"9"` (di luar 1-5), atau deadline `"-1"`. | Program menolak input yang tidak sah, membersihkan *buffer* input, menampilkan pesan kesalahan yang sesuai, dan meminta input ulang tanpa perulangan tak terbatas. | Input non-angka dan nilai di luar rentang ditolak dengan pesan yang jelas, *buffer* bersih, dan program tetap berjalan normal. | Berhasil | Validasi `scanf` dan `bersihkanBuffer` mencegah *infinite loop*. |
| 7 | Validasi kapasitas penuh dan navigasi kembali: Menambahkan data saat kapasitas *array* sudah mencapai 20 item, serta menguji opsi kembali (1 atau 0) di tiap tingkat menu. | Program menghentikan penambahan saat kapasitas mencapai 20 dan menampilkan pesan kapasitas penuh, serta berpindah antar menu/sub-menu sesuai pilihan kembali. | Batas kapasitas maksimal 20 data terjaga dan navigasi kembali ke menu matkul, menu `TUGAS`, menu utama, maupun keluar berjalan sesuai alur. | Berhasil | Batas atas *array* 20 elemen dan alur menu bertingkat terjaga. |

## 2.3 Evaluasi Hasil Pengujian
Berdasarkan hasil eksekusi tujuh kasus uji pada Tabel 1, seluruh skenario menunjukkan
status Berhasil tanpa ditemukan kegagalan logika maupun kesalahan penghentian paksa
(*runtime error*). Pembersihan *buffer* input setelah setiap pembacaan `scanf` efektif mencegah
sisa karakter terbaca pada input berikutnya, dan pemisahan fungsi dengan `main` di bagian
atas menjaga keterbacaan serta modularitas kode[cite: 14].