# tugas-akhir-alprog-c-fathir
Berikut draf `README.md` untuk proyek **Sistem Prioritas Tugas dan Belajar Berbasis Terminal** yang disusun berdasarkan gaya `README.md` acuan dan disesuaikan dengan kode program `main (1).c`, disajikan langsung sebagai teks siap salin ke VS Code.

```markdown
# Sistem Prioritas Tugas dan Belajar Berbasis Terminal

**Tugas Akhir Individu — Mata Kuliah Algoritma dan Pemrograman C**  
* **Nama:** Denis Dwi Fratama  
* **Program Studi:** Mekatronika dan Kecerdasan Buatan  
* **Institusi:** Universitas Pendidikan Indonesia (UPI) Kampus Purwakarta  

---

## Deskripsi Program

Program ini merupakan aplikasi antarmuka baris perintah (*Command-Line Interface* / CLI) yang ditulis dalam bahasa C untuk membantu mahasiswa mengelola daftar tugas serta bahan belajar pada lima mata kuliah (`Alpro`, `Mattek`, `PAI`, `PP`, dan `Ranglis`). Pengguna dapat menambahkan tugas maupun materi baru, menghitung skor prioritas, mengelompokkan tingkat prioritas, mengurutkan item berdasarkan kriteria tertentu, serta mencari tugas atau materi berdasarkan kata kunci.

### Fitur Utama
1. **Perhitungan Skor & Rekapitulasi Prioritas:** Menghitung skor prioritas menggunakan rumus `tingkatKesulitan + (7 - hari)`, mengelompokkan item menjadi **Prioritas Utama** (`>= 8`), **Sedang** (`5–7`), dan **Santai** (`< 5`), serta menampilkan rata-rata skor dan jumlah item mendesak (`<= 2` hari).
2. **Manajemen Tugas & 5 Mata Kuliah:** Menyimpan tugas dan materi belajar dalam larik statis berkapasitas maksimal 20 elemen per daftar tanpa `typedef` maupun makro `#define`, lengkap dengan validasi masukan dan pembersihan *buffer* (`bersihkanBuffer()`).
3. **Pengurutan (*Bubble Sort*):** Mengurutkan tugas maupun materi mata kuliah berdasarkan tiga mode: skor besar ke kecil, tingkat kesulitan besar ke kecil, atau tenggat/sisa hari kecil ke besar.
4. **Pencarian (*Linear Search*):** Menelusuri judul tugas atau topik materi secara berurutan menggunakan `strstr()` untuk menampilkan item yang cocok beserta label prioritas dan total temuannya.

---

## Struktur Folder Repositori

```text
.
├── README.md
├── main.c
└── docs/
    ├── usulan-masalah.md
    ├── rancangan.md
    ├── pengujian.md
    ├── catatan-proses.md
    ├── penggunaan-ai.md
    └── laporan.md

```

---

## Pemetaan Komponen dan Fungsi (`main.c`)

Seluruh kode sumber program berada pada berkas `main.c` tanpa menggunakan `typedef` maupun makro `#define`, dengan pembagian komponen dan fungsi sebagai berikut:

| Komponen / Fungsi | Keterangan |
| --- | --- |
| `struct Tugas` & `struct Materi` | Struktur data untuk menyimpan judul/topik, tingkat kesulitan, tenggat/sisa hari, dan skor prioritas. |
| `main()` | Alur menu utama (`1) TUGAS`, `2) BELAJAR`, `0) KELUAR`), pemilihan mata kuliah, dan validasi masukan. |
| `muatDataAwalTugas()` & `muatAwal...()` | Mengisi data awal tugas (5 item) dan materi untuk `Alpro`, `Mattek`, `PAI`, `PP`, serta `Ranglis`. |
| `hitungSkor()` | Menghitung skor prioritas dengan rumus `tingkatKesulitan + (7 - hari)`. |
| `bersihkanBuffer()` | Membersihkan sisa karakter pada *buffer* masukan standar (`stdin`) menggunakan `getchar()`. |
| `tambahSatuTugas()` & `tambahSatuMateri()` | Menambahkan item baru ke larik statis berkapasitas maksimal 20 elemen setelah validasi. |
| `tampilkanSemuaTugas()` & `tampilkanSemuaMateri()` | Menampilkan daftar tugas atau materi beserta label prioritas dan rekapitulasi. |
| `urutkanTugas()` & `urutkanMateri()` | Mengurutkan data menggunakan algoritma **Bubble Sort** sesuai mode urutan yang dipilih. |
| `cariTugas()` & `cariMateri()` | Mencari tugas atau materi menggunakan algoritma **Linear Search** berbasis `strstr()`. |
| `tampilkanRekapPrioritas()` & `tampilkanRekapMateri()` | Menghitung dan menampilkan rata-rata skor, rekap kategori prioritas, dan jumlah item mendesak. |

---

## Cara Kompilasi dan Menjalankan Program

Pastikan *compiler* bahasa C (seperti **GCC / MinGW**) sudah terpasang pada perangkat Anda.

1. **Buka terminal** di Visual Studio Code dan arahkan ke direktori proyek ini.
2. **Kompilasi kode sumber** dengan perintah berikut:
```bash
gcc main.c -o prioritas_tugas

```


3. **Jalankan program** hasil kompilasi:
* **Windows (Command Prompt / PowerShell):**
```powershell
.\prioritas_tugas.exe

```


* **Linux / macOS:**
```bash
./prioritas_tugas

```




4. Pilih menu `1` untuk **TUGAS**, `2` untuk **BELAJAR** (lalu pilih mata kuliah `1`–`5`), atau `0` untuk **KELUAR**.

---

## Video Presentasi

* **Tautan Video Presentasi (Maksimal 3 Menit):** `https://drive.google.com/drive/folders/1lPUqqzk9VGCMaw-c8qrbTJqbXKU6zzRW?usp=sharing`
