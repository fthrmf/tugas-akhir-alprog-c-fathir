# DOKUMEN PENGUJIAN PERANGKAT LUNAK
## SISTEM PRIORITAS TUGAS DAN BELAJAR BERBASIS TERMINAL

Disusun oleh: fathir muhammad fauzi
Program Studi Mekatronika dan Kecerdasan Buatan  
Mata Kuliah Algoritma dan Pemrograman C - Universitas Pendidikan Indonesia Kampus Purwakarta

---

### 2.1 Tujuan dan Lingkungan Pengujian
Pengujian ini saya lakukan menggunakan metode pengujian fungsional (*black-box testing*) untuk memastikan seluruh fitur utama, perhitungan skor prioritas (`tingkatKesulitan + (7 - hari)`), algoritma pengurutan (*Bubble Sort*), algoritma pencarian (*Linear Search* berbasis `strstr()`), serta mekanisme validasi masukan berjalan sesuai spesifikasi yang telah dirancang. Seluruh skenario diuji pada lingkungan kompilasi GCC melalui terminal pada Visual Studio Code.

### 2.2 Skenario dan Hasil Pengujian
Saya menyusun tujuh kasus uji (*test cases*) yang mencakup skenario alur normal, kondisi batas larik kosong, pencarian data yang ditemukan maupun tidak ditemukan, pengurutan data dengan berbagai mode, kondisi kapasitas penuh, serta penanganan kesalahan format masukan pengguna sebagaimana disajikan pada Tabel 1.

Tabel 1. Hasil Pengujian Kasus Uji Program Sistem Prioritas Tugas dan Belajar

| No. | Skenario / Masukan | Hasil Diharapkan | Hasil Aktual | Status | Catatan |
| --- | --- | --- | --- | --- | --- |
| 1 | Alur normal (tampil data awal dan tambah tugas/materi): Memilih menu TUGAS atau BELAJAR (misalnya Alpro), menambahkan item baru dengan kesulitan dan hari valid. | Menampilkan data awal beserta skor dan rekap prioritas, lalu item baru tersimpan di larik statis dan daftar diperbarui. | Data awal tampil lengkap dengan rekap prioritas, serta tugas atau materi baru tersimpan dan tampil pada daftar. | Berhasil | Perhitungan skor dan rekapitulasi berjalan akurat. |
| 2 | Kondisi data kosong: Menjalankan pengurutan atau pencarian saat jumlah elemen pada daftar tugas atau mata kuliah aktif bernilai 0. | Program tidak mengalami *crash* dan menampilkan pesan bahwa belum ada data tersimpan lalu kembali ke menu. | Program menampilkan pesan pemberitahuan data kosong dengan aman tanpa *runtime error*. | Berhasil | Penanganan batas bawah larik berjalan normal. |
| 3 | Pencarian data ditemukan (*Linear Search*): Memilih opsi cari tugas atau cari materi dan memasukkan kata kunci yang ada pada judul atau topik (misalnya `Alpro` atau `Sort`). | Menampilkan seluruh item yang mengandung kata kunci beserta skor, label prioritas, kesulitan, hari, dan total temuan. | Item yang cocok ditemukan dan seluruh detail atributnya tampil sesuai kriteria pencarian. | Berhasil | Pencocokan *substring* dengan `strstr()` bekerja tepat. |
| 4 | Pencarian data tidak ditemukan (*Linear Search*): Memilih opsi cari tugas atau cari materi dan memasukkan kata kunci yang tidak ada pada daftar. | Menampilkan pesan bahwa tidak ada tugas atau materi yang cocok dengan kata kunci tersebut. | Program mencetak pesan tidak ditemukan dengan `ditemukan == 0` dan kembali ke menu secara normal. | Berhasil | Penanda jumlah temuan bekerja sesuai rancangan. |
| 5 | Pengurutan data (*Bubble Sort*): Memilih opsi urutan pada menu tugas atau belajar (mode 1 skor besar ke kecil, mode 2 kesulitan besar ke kecil, mode 3 hari kecil ke besar). | Urutan elemen berubah sesuai mode yang dipilih dan daftar beserta rekap prioritas ditampilkan kembali. | Urutan item berpindah sesuai kriteria mode 1, 2, atau 3 dan rekap prioritas tampil akurat. | Berhasil | Pertukaran elemen *struct* pada *Bubble Sort* utuh. |
| 6 | Validasi masukan tidak sah: Memasukkan huruf pada menu, angka negatif, kesulitan di luar rentang `1-5`, atau hari `< 0`. | Program menolak masukan tidak valid, membersihkan *input buffer*, menampilkan peringatan, dan meminta ulang tanpa *infinite loop*. | Setiap masukan salah ditolak dengan pesan spesifik dan program tetap berjalan normal. | Berhasil | `bersihkanBuffer()` berbasis `getchar()` dan validasi angka berfungsi baik. |
| 7 | Validasi kapasitas penuh: Menambahkan data saat jumlah elemen pada larik sudah mencapai batas maksimal 20 elemen. | Program menolak penambahan data berlebih dan menampilkan pesan kapasitas penuh (maksimal 20). | Program menampilkan pesan kapasitas penuh dan menghentikan penambahan baru dengan aman. | Berhasil | Batas atas kapasitas larik 20 elemen terjaga. |

### 2.3 Evaluasi Hasil Pengujian
Berdasarkan hasil eksekusi tujuh kasus uji pada Tabel 1, seluruh skenario menunjukkan status **Berhasil** tanpa ditemukan kegagalan logika maupun kesalahan penghentian paksa (*runtime error*). Pembersihan antrean masukan standar menggunakan `bersihkanBuffer()` setelah setiap pembacaan `scanf` terbukti efektif mencegah gangguan masukan pada terminal.