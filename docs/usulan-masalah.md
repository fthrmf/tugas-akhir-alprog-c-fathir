Usulan Masalah: Prioritas Tugas & Belajar | Sistem Penentuan Prioritas Tugas dan Materi Kuliah
1. Konteks dan Pengguna
Program ini ditujukan bagi mahasiswa yang mengelola banyak tugas kuliah sekaligus materi belajar untuk berbagai mata kuliah di tengah jadwal akademik yang padat. Pengguna membutuhkan cara cepat untuk menentukan mana tugas atau topik belajar yang paling mendesak dan sulit agar tidak menumpuk menjelang tenggat waktu atau ujian.

2. Masalah dan Cara Saat Ini
Mahasiswa sering kesulitan menentukan urutan pengerjaan tugas dan belajar karena tenggat waktu (deadline) maupun tingkat kesulitan antar-tugas dan mata kuliah sering bercampur. Selama ini pengelolaan dilakukan secara manual lewat ingatan atau catatan acak, sehingga tugas dengan skor urgensi tinggi kadang terlewat dan materi sulit baru dipelajari mendekati hari ujian.

3. Bukti Empathize
Berdasarkan observasi alur pengelolaan tugas dan belajar mahasiswa di lingkungan perkuliahan, kendala dan kebutuhan utamanya dapat dirangkum sebagai berikut:

Tugas atau materi yang sering terlewat: Tugas dengan deadline dekat atau tingkat kesulitan tinggi sering tertunda karena tidak ada ukuran prioritas yang seragam.

Kendala pengelolaan saat ini: Mencatat secara manual atau mengandalkan ingatan membuat daftar tugas dan materi belajar kurang terstruktur saat jumlahnya mulai banyak.

Kesulitan membagi fokus antar-mata kuliah: Materi belajar dari beberapa mata kuliah mudah tercampur jika tidak dipisahkan dan diurutkan berdasarkan urgensi.

Fitur yang dibutuhkan: Perhitungan skor prioritas otomatis, pengurutan daftar berdasarkan skor/kesulitan/tenggat waktu, rekapitulasi ringkas, pencarian cepat berdasarkan kata kunci, serta validasi input agar program tidak macet saat menerima salah ketik.

4. Solusi dan Manfaat
Program ini adalah aplikasi terminal berbahasa C untuk membantu menyusun prioritas TUGAS dan BELAJAR (mencakup 5 mata kuliah: Alpro, Mattek, PAI, PP, dan Ranglis). Setiap item dihitung skor prioritasnya menggunakan rumus tingkatKesulitan + (7 - hari), lalu dikelompokkan menjadi Prioritas Utama (>= 8), Sedang (5–7), dan Santai (< 5). Program menyediakan menu penambahan data, pengurutan (Bubble Sort), pencarian (Linear Search), rekapitulasi rata-rata skor dan jumlah kategori, serta validasi input angka dengan pembersihan buffer.

5. Batasan
Berjalan di antarmuka terminal berbasis teks tanpa antarmuka grafis dan menyimpan data hanya di memori selama program berjalan (belum menyimpan ke file eksternal).

Kapasitas array bersifat statis maksimal 20 data untuk daftar tugas dan maksimal 20 data untuk masing-masing array mata kuliah (Alpro, Mattek, PAI, PP, Ranglis), tanpa menggunakan typedef maupun #define.

Belum tersedia fitur ubah (edit) atau hapus data tugas maupun materi yang sudah tersimpan.

Pencarian (Linear Search) mencocokkan kata kunci pada judul tugas atau topik materi secara langsung (sensitif terhadap huruf besar/kecil sesuai strstr).

6. Rencana Data, Sorting, dan Searching
Data: Menggunakan dua tipe struct (struct Tugas dengan atribut judul, tingkatKesulitan, dl, skor; dan struct Materi dengan atribut topik, tingkatKesulitan, sisaHariUjian, skor). Daftar tugas memakai satu array berkapasitas 20 (dimuat dengan 5 data awal), sedangkan menu belajar memisahkan 5 array berkapasitas 20 untuk Alpro, Mattek, PAI, PP, dan Ranglis (masing-masing dimuat dengan 2 data awal).

Sorting: Menggunakan Bubble Sort untuk mengurutkan tugas maupun materi berdasarkan skor (besar ke kecil), tingkat kesulitan (besar ke kecil), atau deadline/sisa hari (kecil ke besar).

Searching: Menggunakan Linear Search untuk menelusuri elemen array satu per satu dari indeks awal sampai akhir guna mencari judul tugas atau topik materi yang memuat kata kunci tertentu.

Alasan pemilihan: karena dulu sebelum masuk kuliah saaya ingin membuat sistem asisten yang dapat membantu saya terutama dal# Usulan Masalah: Prioritas Tugas & Belajar | Sistem Penentuan Prioritas Tugas dan Materi Kuliah

## 1. Konteks dan Pengguna
Program ini ditujukan bagi mahasiswa yang mengelola banyak tugas kuliah sekaligus materi belajar untuk berbagai mata kuliah di tengah jadwal akademik yang padat. Pengguna membutuhkan cara cepat untuk menentukan mana tugas atau topik belajar yang paling mendesak dan sulit agar tidak menumpuk menjelang tenggat waktu atau ujian[cite: 14].

## 2. Masalah dan Cara Saat Ini
Mahasiswa sering kesulitan menentukan urutan pengerjaan tugas dan belajar karena tenggat waktu (*deadline*) maupun tingkat kesulitan antar-tugas dan mata kuliah sering bercampur. Selama ini pengelolaan dilakukan secara manual lewat ingatan atau catatan acak, sehingga tugas dengan skor urgensi tinggi kadang terlewat dan materi sulit baru dipelajari mendekati hari ujian[cite: 14].

## 3. Bukti Empathize
Berdasarkan observasi alur pengelolaan tugas dan belajar mahasiswa di lingkungan perkuliahan, kendala dan kebutuhan utamanya dapat dirangkum sebagai berikut:
* **Tugas atau materi yang sering terlewat:** Tugas dengan *deadline* dekat atau tingkat kesulitan tinggi sering tertunda karena tidak ada ukuran prioritas yang seragam
* **Kendala pengelolaan saat ini:** Mencatat secara manual atau mengandalkan ingatan membuat daftar tugas dan materi belajar kurang terstruktur saat jumlahnya mulai banyak
* **Kesulitan membagi fokus antar-mata kuliah:** Materi belajar dari beberapa mata kuliah mudah tercampur jika tidak dipisahkan dan diurutkan berdasarkan urgensi
* **Fitur yang dibutuhkan:** Perhitungan skor prioritas otomatis, pengurutan daftar berdasarkan skor/kesulitan/tenggat waktu, rekapitulasi ringkas, pencarian cepat berdasarkan kata kunci, serta validasi input agar program tidak macet saat menerima salah ketik[cite: 14]

## 4. Solusi dan Manfaat
Program ini adalah aplikasi terminal berbahasa C untuk membantu menyusun prioritas **TUGAS** dan **BELAJAR** (mencakup 5 mata kuliah: Alpro, Mattek, PAI, PP, dan Ranglis). Setiap item dihitung skor prioritasnya menggunakan rumus `tingkatKesulitan + (7 - hari)`, lalu dikelompokkan menjadi **Prioritas Utama** (`>= 8`), **Sedang** (`5–7`), dan **Santai** (`< 5`). Program menyediakan menu penambahan data, pengurutan (*Bubble Sort*), pencarian (*Linear Search*), rekapitulasi rata-rata skor dan jumlah kategori, serta validasi input angka dengan pembersihan *buffer*[cite: 14].

## 5. Batasan
* Berjalan di antarmuka terminal berbasis teks tanpa antarmuka grafis dan menyimpan data hanya di memori selama program berjalan (belum menyimpan ke file eksternal)
* Nilai *deadline* atau sisa hari bersifat statis saat dimasukkan dan tidak berkurang otomatis ketika berganti hari
* Kapasitas *array* bersifat statis maksimal 20 data untuk daftar tugas dan maksimal 20 data untuk masing-masing *array* mata kuliah (Alpro, Mattek, PAI, PP, Ranglis), tanpa menggunakan `typedef` maupun `#define`
* Belum tersedia fitur ubah (*edit*) atau hapus data tugas maupun materi yang sudah tersimpan, serta belum mendukung fitur merangkum atau membuatkan soal
* Pencarian (*Linear Search*) mencocokkan kata kunci pada judul tugas atau topik materi secara langsung (sensitif terhadap huruf besar/kecil sesuai `strstr`)[cite: 14]

## 6. Rencana Data, Sorting, dan Searching
* **Data:** Menggunakan dua tipe `struct` (`struct Tugas` dengan atribut `judul`, `tingkatKesulitan`, `dl`, `skor`; dan `struct Materi` dengan atribut `topik`, `tingkatKesulitan`, `sisaHariUjian`, `skor`). Daftar tugas memakai satu *array* berkapasitas 20 (dimuat dengan 5 data awal), sedangkan menu belajar memisahkan 5 *array* berkapasitas 20 untuk Alpro, Mattek, PAI, PP, dan Ranglis (masing-masing dimuat dengan 2 data awal)
* **Sorting:** Menggunakan *Bubble Sort* untuk mengurutkan tugas maupun materi berdasarkan skor (besar ke kecil), tingkat kesulitan (besar ke kecil), atau *deadline*/sisa hari (kecil ke besar)
* **Searching:** Menggunakan *Linear Search* untuk menelusuri elemen *array* satu per satu dari indeks awal sampai akhir guna mencari judul tugas atau topik materi yang memuat kata kunci tertentu
* **Alasan pemilihan:** Karena sejak sebelum masuk kuliah saya ingin membuat sistem asisten yang dapat membantu saya terutama dalam mengatur prioritas dan belajar[cite: 14]am belajar