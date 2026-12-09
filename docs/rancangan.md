# Rancangan Program: Prioritas Tugas dan Belaja

## 1. Pseudocode

```STRUKTUR Tugas:
    judul : array[100] karakter
    tingkatKesulitan : integer
    dl : integer
    skor : integer

STRUKTUR Materi:
    topik : array[100] karakter
    tingkatKesulitan : integer
    sisaHariUjian : integer
    skor : integer

FUNGSI hitungSkor(tingkatKesulitan, hari):
    x <- 7 - hari
    y <- tingkatKesulitan + x
    KEMBALIKAN y

FUNGSI bersihkanBuffer():
    ULANGI
        c <- bacaSatuKarakter()
    SELAMA c != '\n' DAN c != EOF

FUNGSI muatDataAwalTugas(semuaTugas, jumlahTugas):
    // Memuat 5 data awal tugas, menghitung skor masing-masing, lalu menambah ke semuaTugas
    UNTUK setiap data awal tugas ke-i LAKUKAN
        data[i].skor <- hitungSkor(data[i].tingkatKesulitan, data[i].dl)
        semuaTugas[*jumlahTugas] <- data[i]
        *jumlahTugas <- *jumlahTugas + 1

FUNGSI muatAwalMatkul(arr, jumlah, daftarAwal):
    // Berlaku untuk Alpro, Mattek, PAI, PP, dan Ranglis (masing-masing 2 data awal)
    UNTUK setiap data awal ke-i LAKUKAN
        daftarAwal[i].skor <- hitungSkor(daftarAwal[i].tingkatKesulitan, daftarAwal[i].sisaHariUjian)
        arr[*jumlah] <- daftarAwal[i]
        *jumlah <- *jumlah + 1

FUNGSI tambahSatuTugas(semuaTugas, jumlahTugas, nomorUrut, tingkatKesulitan, dl):
    JIKA *jumlahTugas >= 20 MAKA
        KEMBALIKAN 0
    TAMPILKAN "Judul tugas ke-", nomorUrut
    baru.judul <- bacaBarisTeks(maks 99 karakter)
    PANGGIL bersihkanBuffer()
    baru.tingkatKesulitan <- tingkatKesulitan
    baru.dl <- dl
    baru.skor <- hitungSkor(tingkatKesulitan, dl)
    semuaTugas[*jumlahTugas] <- baru
    *jumlahTugas <- *jumlahTugas + 1
    KEMBALIKAN 1

FUNGSI tambahSatuMateri(arr, jumlah, nomorUrut, tingkatKesulitan, sisaHariUjian):
    JIKA *jumlah >= 20 MAKA
        KEMBALIKAN 0
    TAMPILKAN "Topik materi ke-", nomorUrut
    baru.topik <- bacaBarisTeks(maks 99 karakter)
    PANGGIL bersihkanBuffer()
    baru.tingkatKesulitan <- tingkatKesulitan
    baru.sisaHariUjian <- sisaHariUjian
    baru.skor <- hitungSkor(tingkatKesulitan, sisaHariUjian)
    arr[*jumlah] <- baru
    *jumlah <- *jumlah + 1
    KEMBALIKAN 1

FUNGSI tampilkanRekapPrioritas(semuaTugas, jumlahTugas):
    totalSkor <- 0; jumlahUtama <- 0; jumlahSedang <- 0; jumlahSantai <- 0; jumlahMendesak <- 0
    UNTUK i <- 0 SAMPAI jumlahTugas - 1 LAKUKAN
        totalSkor <- totalSkor + semuaTugas[i].skor
        JIKA semuaTugas[i].skor >= 8 MAKA
            jumlahUtama <- jumlahUtama + 1
        SEBALIKNYA JIKA semuaTugas[i].skor >= 5 MAKA
            jumlahSedang <- jumlahSedang + 1
        SEBALIKNYA
            jumlahSantai <- jumlahSantai + 1
        JIKA semuaTugas[i].dl <= 2 MAKA
            jumlahMendesak <- jumlahMendesak + 1
    rataRataSkor <- JIKA jumlahTugas > 0 MAKA (riil)totalSkor / jumlahTugas SEBALIKNYA 0.0
    TAMPILKAN rekap rata-rata skor, jumlah prioritas utama, sedang, santai, dan deadline <= 2 hari

FUNGSI tampilkanRekapMateri(arr, jumlah):
    totalSkor <- 0; jumlahUtama <- 0; jumlahSedang <- 0; jumlahSantai <- 0; jumlahMendesak <- 0
    UNTUK i <- 0 SAMPAI jumlah - 1 LAKUKAN
        totalSkor <- totalSkor + arr[i].skor
        JIKA arr[i].skor >= 8 MAKA
            jumlahUtama <- jumlahUtama + 1
        SEBALIKNYA JIKA arr[i].skor >= 5 MAKA
            jumlahSedang <- jumlahSedang + 1
        SEBALIKNYA
            jumlahSantai <- jumlahSantai + 1
        JIKA arr[i].sisaHariUjian <= 2 MAKA
            jumlahMendesak <- jumlahMendesak + 1
    rataRataSkor <- JIKA jumlah > 0 MAKA (riil)totalSkor / jumlah SEBALIKNYA 0.0
    TAMPILKAN rekap rata-rata skor, jumlah prioritas utama, sedang, santai, dan ujian <= 2 hari

FUNGSI tampilkanSemuaTugas(semuaTugas, jumlahTugas, judulDaftar):
    TAMPILKAN judulDaftar dan jumlahTugas
    UNTUK i <- 0 SAMPAI jumlahTugas - 1 LAKUKAN
        tentukan labelPrioritas berdasarkan skor (>= 8: "Prioritas Utama", >= 5: "Sedang", lainnya: "Santai")
        TAMPILKAN nomor, judul, skor, labelPrioritas, tingkatKesulitan, dan dl
    PANGGIL tampilkanRekapPrioritas(semuaTugas, jumlahTugas)

FUNGSI tampilkanSemuaMateri(arr, jumlah, judulDaftar):
    TAMPILKAN judulDaftar dan jumlah
    UNTUK i <- 0 SAMPAI jumlah - 1 LAKUKAN
        tentukan labelPrioritas berdasarkan skor (>= 8: "Prioritas Utama", >= 5: "Sedang", lainnya: "Santai")
        TAMPILKAN nomor, topik, skor, labelPrioritas, tingkatKesulitan, dan sisaHariUjian
    PANGGIL tampilkanRekapMateri(arr, jumlah)

FUNGSI urutkanTugas(semuaTugas, jumlahTugas, modeUrut):
    UNTUK i <- 0 SAMPAI jumlahTugas - 2 LAKUKAN
        UNTUK j <- 0 SAMPAI jumlahTugas - 2 - i LAKUKAN
            perluTukar <- 0
            JIKA modeUrut == 1 DAN semuaTugas[j].skor < semuaTugas[j + 1].skor MAKA
                perluTukar <- 1
            SEBALIKNYA JIKA modeUrut == 2 DAN semuaTugas[j].tingkatKesulitan < semuaTugas[j + 1].tingkatKesulitan MAKA
                perluTukar <- 1
            SEBALIKNYA JIKA modeUrut == 3 DAN semuaTugas[j].dl > semuaTugas[j + 1].dl MAKA
                perluTukar <- 1
            JIKA perluTukar == 1 MAKA
                tukar elemen semuaTugas[j] dan semuaTugas[j + 1]

FUNGSI urutkanMateri(arr, jumlah, modeUrut):
    UNTUK i <- 0 SAMPAI jumlah - 2 LAKUKAN
        UNTUK j <- 0 SAMPAI jumlah - 2 - i LAKUKAN
            perluTukar <- 0
            JIKA modeUrut == 1 DAN arr[j].skor < arr[j + 1].skor MAKA
                perluTukar <- 1
            SEBALIKNYA JIKA modeUrut == 2 DAN arr[j].tingkatKesulitan < arr[j + 1].tingkatKesulitan MAKA
                perluTukar <- 1
            SEBALIKNYA JIKA modeUrut == 3 DAN arr[j].sisaHariUjian > arr[j + 1].sisaHariUjian MAKA
                perluTukar <- 1
            JIKA perluTukar == 1 MAKA
                tukar elemen arr[j] dan arr[j + 1]

FUNGSI cariTugas(semuaTugas, jumlahTugas, kataKunci):
    ditemukan <- 0
    TAMPILKAN judul hasil pencarian kataKunci
    UNTUK i <- 0 SAMPAI jumlahTugas - 1 LAKUKAN
        JIKA mengandungSubstring(semuaTugas[i].judul, kataKunci) == BENAR MAKA
            TAMPILKAN rincian tugas ke-i beserta label prioritasnya
            ditemukan <- ditemukan + 1
    JIKA ditemukan == 0 MAKA
        TAMPILKAN pesan tidak ada tugas yang cocok
    SEBALIKNYA
        TAMPILKAN total tugas yang ditemukan

FUNGSI cariMateri(arr, jumlah, namaMatkul, kataKunci):
    ditemukan <- 0
    TAMPILKAN judul hasil pencarian namaMatkul dan kataKunci
    UNTUK i <- 0 SAMPAI jumlah - 1 LAKUKAN
        JIKA mengandungSubstring(arr[i].topik, kataKunci) == BENAR MAKA
            TAMPILKAN rincian materi ke-i beserta label prioritasnya
            ditemukan <- ditemukan + 1
    JIKA ditemukan == 0 MAKA
        TAMPILKAN pesan tidak ada materi yang cocok
    SEBALIKNYA
        TAMPILKAN total materi yang ditemukan

ALGORITMA utama():
    DEKLARASIKAN semuaTugas[20], jumlahTugas <- 0
    DEKLARASIKAN larik materi[20] dan penghitung jumlah untuk Alpro, Mattek, PAI, PP, dan Ranglis
    PANGGIL muatDataAwalTugas dan fungsi muat awal untuk kelima mata kuliah

    ULANGI
        kembaliUtama <- 0
        TAMPILKAN menu utama: 1) TUGAS, 2) BELAJAR, 0) KELUAR
        BACA kegiatan
        JIKA baca kegiatan gagal (bukan angka) MAKA
            PANGGIL bersihkanBuffer()
            TAMPILKAN "Harap masukkan angka!"
            kembaliUtama <- 1
        SEBALIKNYA
            PANGGIL bersihkanBuffer()
            JIKA kegiatan == 1 MAKA
                ULANGI
                    kembaliTugas <- 0
                    TAMPILKAN submenu TUGAS: 1) Tambah, 2) Urutkan, 3) Cari, 0) Kembali
                    BACA kam dan validasi angka + bersihkanBuffer()
                    JIKA kam == 1 MAKA
                        // Tambah sejumlah tugas baru (validasi jumlah, kesulitan 1-5, dl >= 0, kapasitas <= 20), lalu tampilkan semua tugas
                    SEBALIKNYA JIKA kam == 2 MAKA
                        // Jika jumlahTugas > 0: pilih mode urut 1..3, panggil urutkanTugas dan tampilkanSemuaTugas
                    SEBALIKNYA JIKA kam == 3 MAKA
                        // Jika jumlahTugas > 0: baca kataKunci lalu panggil cariTugas
                    SEBALIKNYA JIKA kam == 0 MAKA
                        kembaliUtama <- 1
                    SEBALIKNYA
                        kembaliTugas <- 1
                SELAMA kembaliTugas == 1
            SEBALIKNYA JIKA kegiatan == 2 MAKA
                ULANGI
                    kembaliPilihMatkul <- 0
                    TAMPILKAN pilihan mata kuliah 1..5 atau 0 kembali
                    BACA pilihMatkul dan validasi angka + bersihkanBuffer()
                    JIKA pilihMatkul antara 1..5 MAKA
                        hubungkan pointer arrAktif, jumlahAktif, dan namaMatkul ke mata kuliah terpilih
                        ULANGI
                            kembaliMatkul <- 0
                            TAMPILKAN submenu mata kuliah: 1) Tambah, 2) Urutkan, 3) Cari, 0) Kembali
                            BACA aksiBelajar dan validasi angka + bersihkanBuffer()
                            JIKA aksiBelajar == 1 MAKA
                                // Tambah materi baru (validasi kesulitan 1-5, sisaHari >= 0, kapasitas <= 20), lalu tampilkanSemuaMateri
                            SEBALIKNYA JIKA aksiBelajar == 2 MAKA
                                // Jika *jumlahAktif > 0: pilih mode urut 1..3, panggil urutkanMateri dan tampilkanSemuaMateri
                            SEBALIKNYA JIKA aksiBelajar == 3 MAKA
                                // Jika *jumlahAktif > 0: baca kataKunci lalu panggil cariMateri
                            SEBALIKNYA JIKA aksiBelajar == 0 MAKA
                                kembaliPilihMatkul <- 1
                            SEBALIKNYA
                                kembaliMatkul <- 1
                        SELAMA kembaliMatkul == 1
                    SEBALIKNYA JIKA pilihMatkul == 0 MAKA
                        kembaliUtama <- 1
                    SEBALIKNYA
                        kembaliPilihMatkul <- 1
                SELAMA kembaliPilihMatkul == 1
            SEBALIKNYA JIKA kegiatan == 0 MAKA
                TAMPILKAN "Keluar dari program."
            SEBALIKNYA
                TAMPILKAN "Pilihan tidak valid."
                kembaliUtama <- 1
    SELAMA kembaliUtama == 1
    KEMBALIKAN 0
---

## 3. Daftar Fungsi

| Fungsi | Tanggung jawab |
| --- | --- |
| `main` | Mengatur alur menu utama, menu TUGAS, pemilihan 5 mata kuliah, dan menu BELAJAR |
| `muatDataAwalTugas` | Memuat 5 data awal tugas dan menghitung skor masing-masing |
| `muatAwalAlpro` | Memuat 2 data awal materi mata kuliah Alpro |
| `muatAwalMattek` | Memuat 2 data awal materi mata kuliah Mattek |
| `muatAwalPai` | Memuat 2 data awal materi mata kuliah PAI |
| `muatAwalPp` | Memuat 2 data awal materi mata kuliah PP |
| `muatAwalRanglis` | Memuat 2 data awal materi mata kuliah Ranglis |
| `bersihkanBuffer` | Membuang sisa karakter di buffer input sampai karakter baris baru atau EOF |
| `tambahSatuTugas` | Menambahkan satu tugas baru ke array tugas jika kapasitas masih tersedia |
| `tampilkanSemuaTugas` | Menampilkan seluruh daftar tugas beserta label prioritas dan memanggil rekap tugas |
| `urutkanTugas` | Mengurutkan array tugas dengan Bubble Sort berdasarkan skor, kesulitan, atau deadline |
| `cariTugasLinear` | Mencari indeks tugas pertama yang cocok dengan kata kunci menggunakan Linear Search |
| `cariDanTampilkanTugas` | Membaca kata kunci dan menampilkan seluruh tugas yang cocok |
| `tambahSatuMateri` | Menambahkan satu materi baru ke array mata kuliah aktif jika kapasitas masih tersedia |
| `tampilkanSemuaMateri` | Menampilkan seluruh materi mata kuliah beserta label prioritas dan memanggil rekap materi |
| `urutkanMateri` | Mengurutkan array materi dengan Bubble Sort berdasarkan skor, kesulitan, atau sisa hari |
| `cariMateriLinear` | Mencari indeks materi pertama yang cocok dengan kata kunci menggunakan Linear Search |
| `cariDanTampilkanMateri` | Membaca kata kunci dan menampilkan seluruh materi yang cocok pada mata kuliah aktif |
| `hitungSkor` | Menghitung skor prioritas berdasarkan tingkat kesulitan dan sisa hari |
| `tampilkanRekapPrioritas` | Menghitung dan menampilkan rata-rata skor serta jumlah tugas per kategori |
| `tampilkanRekapMateri` | Menghitung dan menampilkan rata-rata skor serta jumlah materi per kategori |

---

## 4. Kode Program Terstruktur

### Bagian 1: Header, Struct, dan Prototipe Fungsi

```c
/*#include <stdio.h>
#include <string.h>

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

void muatDataAwalTugas(struct Tugas semuaTugas[], int *jumlahTugas);
void muatAwalAlpro(struct Materi arr[], int *jumlah);
void muatAwalMattek(struct Materi arr[], int *jumlah);
void muatAwalPai(struct Materi arr[], int *jumlah);
void muatAwalPp(struct Materi arr[], int *jumlah);
void muatAwalRanglis(struct Materi arr[], int *jumlah);
void bersihkanBuffer(void);
int tambahSatuTugas(struct Tugas semuaTugas[], int *jumlahTugas, int nomorUrut, int tingkatKesulitan, int dl);
void tampilkanSemuaTugas(struct Tugas semuaTugas[], int jumlahTugas, const char *judulDaftar);
void urutkanTugas(struct Tugas semuaTugas[], int jumlahTugas, int modeUrut);
int cariTugasLinear(struct Tugas semuaTugas[], int jumlahTugas, const char *kataKunci);
void cariDanTampilkanTugas(struct Tugas semuaTugas[], int jumlahTugas);
int tambahSatuMateri(struct Materi arr[], int *jumlah, int nomorUrut, int tingkatKesulitan, int sisaHariUjian);
void tampilkanSemuaMateri(struct Materi arr[], int jumlah, const char *judulDaftar);
void urutkanMateri(struct Materi arr[], int jumlah, int modeUrut);
int cariMateriLinear(struct Materi arr[], int jumlah, const char *kataKunci);
void cariDanTampilkanMateri(struct Materi arr[], int jumlah, const char *namaMatkul);
int hitungSkor(int tingkatKesulitan, int hari);
void tampilkanRekapPrioritas(struct Tugas semuaTugas[], int jumlahTugas);
void tampilkanRekapMateri(struct Materi arr[], int jumlah);*/

```

### Bagian 2: Fungsi main

```c
#include <stdio.h>
#include <string.h>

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

void muatDataAwalTugas(struct Tugas semuaTugas[], int *jumlahTugas);
void muatAwalAlpro(struct Materi arr[], int *jumlah);
void muatAwalMattek(struct Materi arr[], int *jumlah);
void muatAwalPai(struct Materi arr[], int *jumlah);
void muatAwalPp(struct Materi arr[], int *jumlah);
void muatAwalRanglis(struct Materi arr[], int *jumlah);
void bersihkanBuffer(void);
int tambahSatuTugas(struct Tugas semuaTugas[], int *jumlahTugas, int nomorUrut, int tingkatKesulitan, int dl);
void tampilkanSemuaTugas(struct Tugas semuaTugas[], int jumlahTugas, const char *judulDaftar);
void urutkanTugas(struct Tugas semuaTugas[], int jumlahTugas, int modeUrut);
void cariTugas(struct Tugas semuaTugas[], int jumlahTugas, const char *kataKunci);
int tambahSatuMateri(struct Materi arr[], int *jumlah, int nomorUrut, int tingkatKesulitan, int sisaHariUjian);
void tampilkanSemuaMateri(struct Materi arr[], int jumlah, const char *judulDaftar);
void urutkanMateri(struct Materi arr[], int jumlah, int modeUrut);
void cariMateri(struct Materi arr[], int jumlah, const char *namaMatkul, const char *kataKunci);
int hitungSkor(int tingkatKesulitan, int hari);
void tampilkanRekapPrioritas(struct Tugas semuaTugas[], int jumlahTugas);
void tampilkanRekapMateri(struct Materi arr[], int jumlah);

int main(void) {
    struct Tugas semuaTugas[20];
    int jumlahTugas = 0;

    struct Materi materiAlpro[20];
    int jumlahAlpro = 0;

    struct Materi materiMattek[20];
    int jumlahMattek = 0;

    struct Materi materiPai[20];
    int jumlahPai = 0;

    struct Materi materiPp[20];
    int jumlahPp = 0;

    struct Materi materiRanglis[20];
    int jumlahRanglis = 0;

    int kegiatan;
    int kembaliUtama;

    muatDataAwalTugas(semuaTugas, &jumlahTugas);
    muatAwalAlpro(materiAlpro, &jumlahAlpro);
    muatAwalMattek(materiMattek, &jumlahMattek);
    muatAwalPai(materiPai, &jumlahPai);
    muatAwalPp(materiPp, &jumlahPp);
    muatAwalRanglis(materiRanglis, &jumlahRanglis);

    do {
        kembaliUtama = 0;
        printf("\nApa yang ingin dilakukan:\n1) TUGAS\n2) BELAJAR\n0) KELUAR\n");

        if (scanf("%d", &kegiatan) != 1) {
            bersihkanBuffer();
            printf("Harap masukkan angka!\n");
            kembaliUtama = 1;
        } else {
            bersihkanBuffer();

            if (kegiatan == 1) {
                int kam;
                int kembaliTugas;

                do {
                    kembaliTugas = 0;
                    printf("\n1) Menambahkan tugas\n2) Mengerjakan tugas-tugas\n3) Cari tugas\n0) Kembali ke menu utama\n");

                    if (scanf("%d", &kam) != 1) {
                        bersihkanBuffer();
                        printf("Harap masukkan angka!\n");
                        kembaliTugas = 1;
                    } else {
                        bersihkanBuffer();

                        if (kam == 1) {
                            int tambahBanyak;
                            printf("Berapa tugas baru yang ingin ditambahkan? (0 untuk batal/kembali): ");

                            if (scanf("%d", &tambahBanyak) != 1) {
                                bersihkanBuffer();
                                printf("Harap masukkan angka!\n");
                                kembaliTugas = 1;
                            } else {
                                bersihkanBuffer();

                                if (tambahBanyak < 0) {
                                    printf("Jumlah tugas tidak boleh negatif.\n");
                                    kembaliTugas = 1;
                                } else if (tambahBanyak > 0) {
                                    for (int k = 0; k < tambahBanyak; k++) {
                                        int tingkatKesulitan, dl, status;
                                        int inputAngkaValid = 1;

                                        printf("\n--- Input Tugas ke-%d ---\n", k + 1);
                                        printf("Masukkan tingkat kesulitan (1-5): ");
                                        if (scanf("%d", &tingkatKesulitan) != 1) {
                                            bersihkanBuffer();
                                            printf("Harap masukkan angka untuk tingkat kesulitan!\n");
                                            inputAngkaValid = 0;
                                        } else {
                                            bersihkanBuffer();
                                        }

                                        if (inputAngkaValid == 1) {
                                            printf("Masukkan deadline tugas (sisa hari, >= 0): ");
                                            if (scanf("%d", &dl) != 1) {
                                                bersihkanBuffer();
                                                printf("Harap masukkan angka untuk deadline!\n");
                                                inputAngkaValid = 0;
                                            } else {
                                                bersihkanBuffer();
                                            }
                                        }

                                        if (inputAngkaValid == 1) {
                                            if (tingkatKesulitan < 1 || tingkatKesulitan > 5 || dl < 0) {
                                                printf("Input tidak valid! Kesulitan harus 1-5 dan deadline tidak boleh negatif.\n");
                                            } else {
                                                status = tambahSatuTugas(semuaTugas, &jumlahTugas, k + 1, tingkatKesulitan, dl);
                                                if (status == 0) {
                                                    printf("Kapasitas penuh! Maksimal 20 tugas.\n");
                                                    break;
                                                }
                                            }
                                        }
                                    }

                                    tampilkanSemuaTugas(semuaTugas, jumlahTugas, "DAFTAR SEMUA TUGAS");
                                }

                                if (kembaliTugas == 0) {
                                    int respon;
                                    printf("\nKembali ke menu TUGAS? (1 = Ya, 0 = Kembali ke menu utama): ");
                                    if (scanf("%d", &respon) != 1) {
                                        bersihkanBuffer();
                                        printf("Harap masukkan angka! Kembali ke menu TUGAS.\n");
                                        kembaliTugas = 1;
                                    } else {
                                        bersihkanBuffer();
                                        if (respon == 1) {
                                            kembaliTugas = 1;
                                        } else if (respon == 0) {
                                            kembaliUtama = 1;
                                        } else {
                                            printf("Pilihan tidak valid. Kembali ke menu TUGAS.\n");
                                            kembaliTugas = 1;
                                        }
                                    }
                                }
                            }
                        } else if (kam == 2) {
                            if (jumlahTugas == 0) {
                                printf("Belum ada tugas tersimpan.\n");
                                kembaliTugas = 1;
                            } else {
                                int modeUrut;
                                printf("Pilih urutan tampilan tugas:\n");
                                printf("1) Skor besar ke kecil\n");
                                printf("2) Tingkat kesulitan besar ke kecil\n");
                                printf("3) Deadline kecil ke besar\n");
                                printf("0) Kembali\n");

                                if (scanf("%d", &modeUrut) != 1) {
                                    bersihkanBuffer();
                                    printf("Harap masukkan angka!\n");
                                    kembaliTugas = 1;
                                } else {
                                    bersihkanBuffer();

                                    if (modeUrut == 1) {
                                        urutkanTugas(semuaTugas, jumlahTugas, 1);
                                        tampilkanSemuaTugas(semuaTugas, jumlahTugas, "URUTAN: SKOR BESAR KE KECIL");
                                    } else if (modeUrut == 2) {
                                        urutkanTugas(semuaTugas, jumlahTugas, 2);
                                        tampilkanSemuaTugas(semuaTugas, jumlahTugas, "URUTAN: KESULITAN BESAR KE KECIL");
                                    } else if (modeUrut == 3) {
                                        urutkanTugas(semuaTugas, jumlahTugas, 3);
                                        tampilkanSemuaTugas(semuaTugas, jumlahTugas, "URUTAN: DEADLINE KECIL KE BESAR");
                                    } else if (modeUrut == 0) {
                                        kembaliTugas = 1;
                                    } else {
                                        printf("Pilihan urutan tidak valid.\n");
                                        kembaliTugas = 1;
                                    }
                                }
                            }

                            if (kembaliTugas == 0) {
                                int respon;
                                printf("\nKembali ke menu TUGAS? (1 = Ya, 0 = Kembali ke menu utama): ");
                                if (scanf("%d", &respon) != 1) {
                                    bersihkanBuffer();
                                    printf("Harap masukkan angka! Kembali ke menu TUGAS.\n");
                                    kembaliTugas = 1;
                                } else {
                                    bersihkanBuffer();
                                    if (respon == 1) {
                                        kembaliTugas = 1;
                                    } else if (respon == 0) {
                                        kembaliUtama = 1;
                                    } else {
                                        printf("Pilihan tidak valid. Kembali ke menu TUGAS.\n");
                                        kembaliTugas = 1;
                                    }
                                }
                            }
                        } else if (kam == 3) {
                            if (jumlahTugas == 0) {
                                printf("Belum ada tugas tersimpan untuk dicari.\n");
                                kembaliTugas = 1;
                            } else {
                                char kataKunci[100];
                                printf("Masukkan kata kunci judul tugas: ");
                                if (scanf(" %99[^\n]", kataKunci) == 1) {
                                    bersihkanBuffer();
                                    cariTugas(semuaTugas, jumlahTugas, kataKunci);
                                } else {
                                    bersihkanBuffer();
                                    printf("Kata kunci tidak valid.\n");
                                }

                                int respon;
                                printf("\nKembali ke menu TUGAS? (1 = Ya, 0 = Kembali ke menu utama): ");
                                if (scanf("%d", &respon) != 1) {
                                    bersihkanBuffer();
                                    printf("Harap masukkan angka! Kembali ke menu TUGAS.\n");
                                    kembaliTugas = 1;
                                } else {
                                    bersihkanBuffer();
                                    if (respon == 1) {
                                        kembaliTugas = 1;
                                    } else if (respon == 0) {
                                        kembaliUtama = 1;
                                    } else {
                                        printf("Pilihan tidak valid. Kembali ke menu TUGAS.\n");
                                        kembaliTugas = 1;
                                    }
                                }
                            }
                        } else if (kam == 0) {
                            kembaliUtama = 1;
                        } else {
                            printf("Pilihan tidak valid.\n");
                            kembaliTugas = 1;
                        }
                    }
                } while (kembaliTugas == 1);
            } else if (kegiatan == 2) {
                int pilihMatkul;
                int kembaliPilihMatkul;

                do {
                    kembaliPilihMatkul = 0;
                    printf("\nPilih mata kuliah:\n");
                    printf("1) Alpro\n");
                    printf("2) Mattek\n");
                    printf("3) PAI\n");
                    printf("4) PP\n");
                    printf("5) Ranglis\n");
                    printf("0) Kembali ke menu utama\n");

                    if (scanf("%d", &pilihMatkul) != 1) {
                        bersihkanBuffer();
                        printf("Harap masukkan angka!\n");
                        kembaliPilihMatkul = 1;
                    } else {
                        bersihkanBuffer();

                        if (pilihMatkul >= 1 && pilihMatkul <= 5) {
                            struct Materi *arrAktif;
                            int *jumlahAktif;
                            const char *namaMatkul;

                            if (pilihMatkul == 1) {
                                arrAktif = materiAlpro;
                                jumlahAktif = &jumlahAlpro;
                                namaMatkul = "Alpro";
                            } else if (pilihMatkul == 2) {
                                arrAktif = materiMattek;
                                jumlahAktif = &jumlahMattek;
                                namaMatkul = "Mattek";
                            } else if (pilihMatkul == 3) {
                                arrAktif = materiPai;
                                jumlahAktif = &jumlahPai;
                                namaMatkul = "PAI";
                            } else if (pilihMatkul == 4) {
                                arrAktif = materiPp;
                                jumlahAktif = &jumlahPp;
                                namaMatkul = "PP";
                            } else {
                                arrAktif = materiRanglis;
                                jumlahAktif = &jumlahRanglis;
                                namaMatkul = "Ranglis";
                            }

                            int aksiBelajar;
                            int kembaliMatkul;

                            do {
                                kembaliMatkul = 0;
                                printf("\n[%s]\n1) Menambahkan materi\n2) Belajar / mengulas materi\n3) Cari materi\n0) Kembali ke pilih mata kuliah\n", namaMatkul);

                                if (scanf("%d", &aksiBelajar) != 1) {
                                    bersihkanBuffer();
                                    printf("Harap masukkan angka!\n");
                                    kembaliMatkul = 1;
                                } else {
                                    bersihkanBuffer();

                                    if (aksiBelajar == 1) {
                                        int tambahBanyak;
                                        printf("Berapa materi baru yang ingin ditambahkan? (0 untuk batal/kembali): ");

                                        if (scanf("%d", &tambahBanyak) != 1) {
                                            bersihkanBuffer();
                                            printf("Harap masukkan angka!\n");
                                            kembaliMatkul = 1;
                                        } else {
                                            bersihkanBuffer();

                                            if (tambahBanyak < 0) {
                                                printf("Jumlah materi tidak boleh negatif.\n");
                                                kembaliMatkul = 1;
                                            } else if (tambahBanyak > 0) {
                                                for (int k = 0; k < tambahBanyak; k++) {
                                                    int tingkatKesulitan, sisaHari, status;
                                                    int inputAngkaValid = 1;

                                                    printf("\n--- Input Materi %s ke-%d ---\n", namaMatkul, k + 1);
                                                    printf("Masukkan tingkat kesulitan (1-5): ");
                                                    if (scanf("%d", &tingkatKesulitan) != 1) {
                                                        bersihkanBuffer();
                                                        printf("Harap masukkan angka untuk tingkat kesulitan!\n");
                                                        inputAngkaValid = 0;
                                                    } else {
                                                        bersihkanBuffer();
                                                    }

                                                    if (inputAngkaValid == 1) {
                                                        printf("Masukkan sisa hari target/ujian (>= 0): ");
                                                        if (scanf("%d", &sisaHari) != 1) {
                                                            bersihkanBuffer();
                                                            printf("Harap masukkan angka untuk sisa hari!\n");
                                                            inputAngkaValid = 0;
                                                        } else {
                                                            bersihkanBuffer();
                                                        }
                                                    }

                                                    if (inputAngkaValid == 1) {
                                                        if (tingkatKesulitan < 1 || tingkatKesulitan > 5 || sisaHari < 0) {
                                                            printf("Input tidak valid! Kesulitan harus 1-5 dan sisa hari tidak boleh negatif.\n");
                                                        } else {
                                                            status = tambahSatuMateri(arrAktif, jumlahAktif, k + 1, tingkatKesulitan, sisaHari);
                                                            if (status == 0) {
                                                                printf("Kapasitas penuh! Maksimal 20 materi per mata kuliah.\n");
                                                                break;
                                                            }
                                                        }
                                                    }
                                                }

                                                tampilkanSemuaMateri(arrAktif, *jumlahAktif, namaMatkul);
                                            }

                                            if (kembaliMatkul == 0) {
                                                int respon;
                                                printf("\nKembali ke menu %s? (1 = Ya, 0 = Kembali ke pilih matkul): ", namaMatkul);
                                                if (scanf("%d", &respon) != 1) {
                                                    bersihkanBuffer();
                                                    printf("Harap masukkan angka! Kembali ke menu %s.\n", namaMatkul);
                                                    kembaliMatkul = 1;
                                                } else {
                                                    bersihkanBuffer();
                                                    if (respon == 1) {
                                                        kembaliMatkul = 1;
                                                    } else if (respon == 0) {
                                                        kembaliPilihMatkul = 1;
                                                    } else {
                                                        printf("Pilihan tidak valid. Kembali ke menu %s.\n", namaMatkul);
                                                        kembaliMatkul = 1;
                                                    }
                                                }
                                            }
                                        }
                                    } else if (aksiBelajar == 2) {
                                        if (*jumlahAktif == 0) {
                                            printf("Belum ada materi tersimpan untuk %s.\n", namaMatkul);
                                            kembaliMatkul = 1;
                                        } else {
                                            int modeUrut;
                                            printf("Pilih urutan belajar materi (%s):\n", namaMatkul);
                                            printf("1) Skor besar ke kecil\n");
                                            printf("2) Tingkat kesulitan besar ke kecil\n");
                                            printf("3) Sisa hari kecil ke besar\n");
                                            printf("0) Kembali\n");

                                            if (scanf("%d", &modeUrut) != 1) {
                                                bersihkanBuffer();
                                                printf("Harap masukkan angka!\n");
                                                kembaliMatkul = 1;
                                            } else {
                                                bersihkanBuffer();

                                                if (modeUrut == 1) {
                                                    urutkanMateri(arrAktif, *jumlahAktif, 1);
                                                    tampilkanSemuaMateri(arrAktif, *jumlahAktif, namaMatkul);
                                                } else if (modeUrut == 2) {
                                                    urutkanMateri(arrAktif, *jumlahAktif, 2);
                                                    tampilkanSemuaMateri(arrAktif, *jumlahAktif, namaMatkul);
                                                } else if (modeUrut == 3) {
                                                    urutkanMateri(arrAktif, *jumlahAktif, 3);
                                                    tampilkanSemuaMateri(arrAktif, *jumlahAktif, namaMatkul);
                                                } else if (modeUrut == 0) {
                                                    kembaliMatkul = 1;
                                                } else {
                                                    printf("Pilihan urutan tidak valid.\n");
                                                    kembaliMatkul = 1;
                                                }
                                            }
                                        }

                                        if (kembaliMatkul == 0) {
                                            int respon;
                                            printf("\nKembali ke menu %s? (1 = Ya, 0 = Kembali ke pilih matkul): ", namaMatkul);
                                            if (scanf("%d", &respon) != 1) {
                                                bersihkanBuffer();
                                                printf("Harap masukkan angka! Kembali ke menu %s.\n", namaMatkul);
                                                kembaliMatkul = 1;
                                            } else {
                                                bersihkanBuffer();
                                                if (respon == 1) {
                                                    kembaliMatkul = 1;
                                                } else if (respon == 0) {
                                                    kembaliPilihMatkul = 1;
                                                } else {
                                                    printf("Pilihan tidak valid. Kembali ke menu %s.\n", namaMatkul);
                                                    kembaliMatkul = 1;
                                                }
                                            }
                                        }
                                    } else if (aksiBelajar == 3) {
                                        if (*jumlahAktif == 0) {
                                            printf("Belum ada materi tersimpan untuk %s.\n", namaMatkul);
                                            kembaliMatkul = 1;
                                        } else {
                                            char kataKunci[100];
                                            printf("Masukkan kata kunci topik materi (%s): ", namaMatkul);
                                            if (scanf(" %99[^\n]", kataKunci) == 1) {
                                                bersihkanBuffer();
                                                cariMateri(arrAktif, *jumlahAktif, namaMatkul, kataKunci);
                                            } else {
                                                bersihkanBuffer();
                                                printf("Kata kunci tidak valid.\n");
                                            }

                                            int respon;
                                            printf("\nKembali ke menu %s? (1 = Ya, 0 = Kembali ke pilih matkul): ", namaMatkul);
                                            if (scanf("%d", &respon) != 1) {
                                                bersihkanBuffer();
                                                printf("Harap masukkan angka! Kembali ke menu %s.\n", namaMatkul);
                                                kembaliMatkul = 1;
                                            } else {
                                                bersihkanBuffer();
                                                if (respon == 1) {
                                                    kembaliMatkul = 1;
                                                } else if (respon == 0) {
                                                    kembaliPilihMatkul = 1;
                                                } else {
                                                    printf("Pilihan tidak valid. Kembali ke menu %s.\n", namaMatkul);
                                                    kembaliMatkul = 1;
                                                }
                                            }
                                        }
                                    } else if (aksiBelajar == 0) {
                                        kembaliPilihMatkul = 1;
                                    } else {
                                        printf("Pilihan tidak valid.\n");
                                        kembaliMatkul = 1;
                                    }
                                }
                            } while (kembaliMatkul == 1);
                        } else if (pilihMatkul == 0) {
                            kembaliUtama = 1;
                        } else {
                            printf("Pilihan mata kuliah tidak valid.\n");
                            kembaliPilihMatkul = 1;
                        }
                    }
                } while (kembaliPilihMatkul == 1);
            } else if (kegiatan == 0) {
                printf("Keluar dari program.\n");
            } else {
                printf("Pilihan tidak valid.\n");
                kembaliUtama = 1;
            }
        }
    } while (kembaliUtama == 1);

    return 0;
}

```

### Bagian 3: Fungsi-Fungsi Terpisah (Urut Sesuai Pemakaian)

```c
void muatDataAwalTugas(struct Tugas semuaTugas[], int *jumlahTugas) {
    struct Tugas awal[5] = {
        {"Laporan Praktikum Alpro", 4, 2, 0},
        {"Latihan Pointer dan Struct", 3, 5, 0},
        {"Revisi Flowchart Tugas Akhir", 5, 1, 0},
        {"Ringkasan Materi Sorting", 2, 6, 0},
        {"Persiapan Demo Program", 4, 3, 0}
    };

    for (int i = 0; i < 5; i++) {
        awal[i].skor = hitungSkor(awal[i].tingkatKesulitan, awal[i].dl);
        semuaTugas[*jumlahTugas] = awal[i];
        (*jumlahTugas)++;
    }
}

void muatAwalAlpro(struct Materi arr[], int *jumlah) {
    struct Materi awal[2] = {
        {"Array dan Struct di C", 4, 2, 0},
        {"Bubble Sort dan Searching", 3, 4, 0}
    };

    for (int i = 0; i < 2; i++) {
        awal[i].skor = hitungSkor(awal[i].tingkatKesulitan, awal[i].sisaHariUjian);
        arr[*jumlah] = awal[i];
        (*jumlah)++;
    }
}

void muatDataAwalTugas(struct Tugas semuaTugas[], int *jumlahTugas) {
    struct Tugas awal[5] = {
        {"Laporan Praktikum Alpro", 4, 2, 0},
        {"Latihan Pointer dan Struct", 3, 5, 0},
        {"Revisi Flowchart Tugas Akhir", 5, 1, 0},
        {"Ringkasan Materi Sorting", 2, 6, 0},
        {"Persiapan Demo Program", 4, 3, 0}
    };

    for (int i = 0; i < 5; i++) {
        awal[i].skor = hitungSkor(awal[i].tingkatKesulitan, awal[i].dl);
        semuaTugas[*jumlahTugas] = awal[i];
        (*jumlahTugas)++;
    }
}

void muatAwalAlpro(struct Materi arr[], int *jumlah) {
    struct Materi awal[2] = {
        {"Array dan Struct di C", 4, 2, 0},
        {"Bubble Sort dan Searching", 3, 4, 0}
    };

    for (int i = 0; i < 2; i++) {
        awal[i].skor = hitungSkor(awal[i].tingkatKesulitan, awal[i].sisaHariUjian);
        arr[*jumlah] = awal[i];
        (*jumlah)++;
    }
}

void muatAwalMattek(struct Materi arr[], int *jumlah) {
    struct Materi awal[2] = {
        {"Logika Proposisi dan Himpunan", 4, 2, 0},
        {"Relasi, Fungsi, dan Graf", 3, 5, 0}
    };

    for (int i = 0; i < 2; i++) {
        awal[i].skor = hitungSkor(awal[i].tingkatKesulitan, awal[i].sisaHariUjian);
        arr[*jumlah] = awal[i];
        (*jumlah)++;
    }
}

void muatAwalPai(struct Materi arr[], int *jumlah) {
    struct Materi awal[2] = {
        {"Adab Menuntut Ilmu dan Akhlak", 2, 6, 0},
        {"Etika Bermasyarakat dalam Islam", 3, 4, 0}
    };

    for (int i = 0; i < 2; i++) {
        awal[i].skor = hitungSkor(awal[i].tingkatKesulitan, awal[i].sisaHariUjian);
        arr[*jumlah] = awal[i];
        (*jumlah)++;
    }
}

void muatAwalPp(struct Materi arr[], int *jumlah) {
    struct Materi awal[2] = {
        {"Pancasila sebagai Dasar Negara", 2, 5, 0},
        {"Konstitusi dan Hak Warga Negara", 3, 3, 0}
    };

    for (int i = 0; i < 2; i++) {
        awal[i].skor = hitungSkor(awal[i].tingkatKesulitan, awal[i].sisaHariUjian);
        arr[*jumlah] = awal[i];
        (*jumlah)++;
    }
}

void muatAwalRanglis(struct Materi arr[], int *jumlah) {
    struct Materi awal[2] = {
        {"Hukum Kirchoff dan Analisis Nodal", 5, 1, 0},
        {"Rangkaian Seri-Paralel dan Teorema Thevenin", 4, 3, 0}
    };

    for (int i = 0; i < 2; i++) {
        awal[i].skor = hitungSkor(awal[i].tingkatKesulitan, awal[i].sisaHariUjian);
        arr[*jumlah] = awal[i];
        (*jumlah)++;
    }
}

void bersihkanBuffer(void) {
    int c;
    while ((c = getchar()) != '\n' && c != EOF) {
    }
}

int tambahSatuTugas(struct Tugas semuaTugas[], int *jumlahTugas, int nomorUrut, int tingkatKesulitan, int dl) {
    struct Tugas baru;

    if (*jumlahTugas >= 20) {
        return 0;
    }

    printf("Judul tugas ke-%d: ", nomorUrut);
    scanf(" %99[^\n]", baru.judul);
    bersihkanBuffer();

    baru.tingkatKesulitan = tingkatKesulitan;
    baru.dl = dl;
    baru.skor = hitungSkor(tingkatKesulitan, dl);

    semuaTugas[*jumlahTugas] = baru;
    (*jumlahTugas)++;

    return 1;
}

int tambahSatuMateri(struct Materi arr[], int *jumlah, int nomorUrut, int tingkatKesulitan, int sisaHariUjian) {
    struct Materi baru;

    if (*jumlah >= 20) {
        return 0;
    }

    printf("Topik materi ke-%d: ", nomorUrut);
    scanf(" %99[^\n]", baru.topik);
    bersihkanBuffer();

    baru.tingkatKesulitan = tingkatKesulitan;
    baru.sisaHariUjian = sisaHariUjian;
    baru.skor = hitungSkor(tingkatKesulitan, sisaHariUjian);

    arr[*jumlah] = baru;
    (*jumlah)++;

    return 1;
}

int hitungSkor(int tingkatKesulitan, int hari) {
    int x = 7 - hari;
    int y = tingkatKesulitan + x;
    return y;
}

void tampilkanSemuaTugas(struct Tugas semuaTugas[], int jumlahTugas, const char *judulDaftar) {
    printf("\n=== %s (%d item) ===\n", judulDaftar, jumlahTugas);
    for (int i = 0; i < jumlahTugas; i++) {
        const char *labelPrioritas;
        if (semuaTugas[i].skor >= 8) {
            labelPrioritas = "Prioritas Utama";
        } else if (semuaTugas[i].skor >= 5) {
            labelPrioritas = "Sedang";
        } else {
            labelPrioritas = "Santai";
        }

        printf("%d. %s | Skor: %d (%s) | Kesulitan: %d | Deadline: %d hari\n",
               i + 1,
               semuaTugas[i].judul,
               semuaTugas[i].skor,
               labelPrioritas,
               semuaTugas[i].tingkatKesulitan,
               semuaTugas[i].dl);
    }

    tampilkanRekapPrioritas(semuaTugas, jumlahTugas);
}

void urutkanTugas(struct Tugas semuaTugas[], int jumlahTugas, int modeUrut) {
    struct Tugas temp;

    for (int i = 0; i < jumlahTugas - 1; i++) {
        for (int j = 0; j < jumlahTugas - 1 - i; j++) {
            int perluTukar = 0;

            if (modeUrut == 1) {
                if (semuaTugas[j].skor < semuaTugas[j + 1].skor) {
                    perluTukar = 1;
                }
            } else if (modeUrut == 2) {
                if (semuaTugas[j].tingkatKesulitan < semuaTugas[j + 1].tingkatKesulitan) {
                    perluTukar = 1;
                }
            } else if (modeUrut == 3) {
                if (semuaTugas[j].dl > semuaTugas[j + 1].dl) {
                    perluTukar = 1;
                }
            }

            if (perluTukar == 1) {
                temp = semuaTugas[j];
                semuaTugas[j] = semuaTugas[j + 1];
                semuaTugas[j + 1] = temp;
            }
        }
    }
}

void cariTugas(struct Tugas semuaTugas[], int jumlahTugas, const char *kataKunci) {
    int ditemukan = 0;

    printf("\n=== HASIL PENCARIAN TUGAS: \"%s\" ===\n", kataKunci);
    for (int i = 0; i < jumlahTugas; i++) {
        if (strstr(semuaTugas[i].judul, kataKunci) != NULL) {
            const char *labelPrioritas;
            if (semuaTugas[i].skor >= 8) {
                labelPrioritas = "Prioritas Utama";
            } else if (semuaTugas[i].skor >= 5) {
                labelPrioritas = "Sedang";
            } else {
                labelPrioritas = "Santai";
            }

            printf("%d. %s | Skor: %d (%s) | Kesulitan: %d | Deadline: %d hari\n",
                   i + 1,
                   semuaTugas[i].judul,
                   semuaTugas[i].skor,
                   labelPrioritas,
                   semuaTugas[i].tingkatKesulitan,
                   semuaTugas[i].dl);
            ditemukan++;
        }
    }

    if (ditemukan == 0) {
        printf("Tidak ada tugas yang cocok dengan kata kunci \"%s\".\n", kataKunci);
    } else {
        printf("Total ditemukan: %d tugas.\n", ditemukan);
    }
}

void urutkanMateri(struct Materi arr[], int jumlah, int modeUrut) {
    struct Materi temp;

    for (int i = 0; i < jumlah - 1; i++) {
        for (int j = 0; j < jumlah - 1 - i; j++) {
            int perluTukar = 0;

            if (modeUrut == 1) {
                if (arr[j].skor < arr[j + 1].skor) {
                    perluTukar = 1;
                }
            } else if (modeUrut == 2) {
                if (arr[j].tingkatKesulitan < arr[j + 1].tingkatKesulitan) {
                    perluTukar = 1;
                }
            } else if (modeUrut == 3) {
                if (arr[j].sisaHariUjian > arr[j + 1].sisaHariUjian) {
                    perluTukar = 1;
                }
            }

            if (perluTukar == 1) {
                temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}

void cariMateri(struct Materi arr[], int jumlah, const char *namaMatkul, const char *kataKunci) {
    int ditemukan = 0;

    printf("\n=== HASIL PENCARIAN MATERI [%s]: \"%s\" ===\n", namaMatkul, kataKunci);
    for (int i = 0; i < jumlah; i++) {
        if (strstr(arr[i].topik, kataKunci) != NULL) {
            const char *labelPrioritas;
            if (arr[i].skor >= 8) {
                labelPrioritas = "Prioritas Utama";
            } else if (arr[i].skor >= 5) {
                labelPrioritas = "Sedang";
            } else {
                labelPrioritas = "Santai";
            }

            printf("%d. %s | Skor: %d (%s) | Kesulitan: %d | Sisa Hari: %d hari\n",
                   i + 1,
                   arr[i].topik,
                   arr[i].skor,
                   labelPrioritas,
                   arr[i].tingkatKesulitan,
                   arr[i].sisaHariUjian);
            ditemukan++;
        }
    }

    if (ditemukan == 0) {
        printf("Tidak ada materi %s yang cocok dengan kata kunci \"%s\".\n", namaMatkul, kataKunci);
    } else {
        printf("Total ditemukan: %d materi.\n", ditemukan);
    }
}

void tampilkanSemuaMateri(struct Materi arr[], int jumlah, const char *judulDaftar) {
    printf("\n=== %s (%d materi) ===\n", judulDaftar, jumlah);
    for (int i = 0; i < jumlah; i++) {
        const char *labelPrioritas;
        if (arr[i].skor >= 8) {
            labelPrioritas = "Prioritas Utama";
        } else if (arr[i].skor >= 5) {
            labelPrioritas = "Sedang";
        } else {
            labelPrioritas = "Santai";
        }

        printf("%d. %s | Skor: %d (%s) | Kesulitan: %d | Sisa Hari: %d hari\n",
               i + 1,
               arr[i].topik,
               arr[i].skor,
               labelPrioritas,
               arr[i].tingkatKesulitan,
               arr[i].sisaHariUjian);
    }

    tampilkanRekapMateri(arr, jumlah);
}

void tampilkanRekapPrioritas(struct Tugas semuaTugas[], int jumlahTugas) {
    int totalSkor = 0;
    int jumlahUtama = 0;
    int jumlahSedang = 0;
    int jumlahSantai = 0;
    int jumlahMendesak = 0;

    for (int i = 0; i < jumlahTugas; i++) {
        totalSkor += semuaTugas[i].skor;

        if (semuaTugas[i].skor >= 8) {
            jumlahUtama++;
        } else if (semuaTugas[i].skor >= 5) {
            jumlahSedang++;
        } else {
            jumlahSantai++;
        }

        if (semuaTugas[i].dl <= 2) {
            jumlahMendesak++;
        }
    }

    double rataRataSkor = (jumlahTugas > 0) ? (double)totalSkor / jumlahTugas : 0.0;

    printf("\n--- REKAP PRIORITAS TUGAS ---\n");
    printf("Rata-rata skor        : %.2f\n", rataRataSkor);
    printf("Prioritas Utama (>=8) : %d tugas\n", jumlahUtama);
    printf("Prioritas Sedang (5-7): %d tugas\n", jumlahSedang);
    printf("Prioritas Santai (<5) : %d tugas\n", jumlahSantai);
    printf("Deadline <= 2 hari    : %d tugas\n", jumlahMendesak);
}

void tampilkanRekapMateri(struct Materi arr[], int jumlah) {
    int totalSkor = 0;
    int jumlahUtama = 0;
    int jumlahSedang = 0;
    int jumlahSantai = 0;
    int jumlahMendesak = 0;

    for (int i = 0; i < jumlah; i++) {
        totalSkor += arr[i].skor;

        if (arr[i].skor >= 8) {
            jumlahUtama++;
        } else if (arr[i].skor >= 5) {
            jumlahSedang++;
        } else {
            jumlahSantai++;
        }

        if (arr[i].sisaHariUjian <= 2) {
            jumlahMendesak++;
        }
    }

    double rataRataSkor = (jumlah > 0) ? (double)totalSkor / jumlah : 0.0;

    printf("\n--- REKAP PRIORITAS BELAJAR ---\n");
    printf("Rata-rata skor        : %.2f\n", rataRataSkor);
    printf("Prioritas Utama (>=8) : %d materi\n", jumlahUtama);
    printf("Prioritas Sedang (5-7): %d materi\n", jumlahSedang);
    printf("Prioritas Santai (<5) : %d materi\n", jumlahSantai);
    printf("Ujian <= 2 hari       : %d materi\n", jumlahMendesak);
}

```

---

##  Kendala dan Upaya Perbaikan

Kendala:bertemu dengan banyak line merah kesulitan saat pembesuhan buffer

Upaya perbaikan:mempelajari ulang materi lalu jika masih tetap terjadi eror meminta ai untuk memperbaiki eror dan mempelajari ulang