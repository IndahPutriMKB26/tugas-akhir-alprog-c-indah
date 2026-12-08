# Pengujian

# Pengujian

| No. | Skenario / input | Hasil diharapkan | Hasil aktual | Status | Catatan |
|---|---|---|---|---|---|
| 1 | Alur normal: menu 1, jenis Magang, nama "Magang Backend", instansi "PT ALTO Network", deadline 13 hari lagi, lalu menu 2 | Data tersimpan dengan ID 1, tampil di daftar dengan status Belum Daftar dan sisa 13 hari | "Berhasil ditambahkan dengan ID 1." dan baris data tampil dengan sisa "13 hari" (lihat Output 1) | Berhasil | |
| 2 | Menu 2 dan menu 9 saat belum ada data | Muncul "Belum ada data." tanpa error | "Belum ada data." muncul 2 kali, program tidak crash (lihat Output 2) | Berhasil | |
| 3 | Menu 4, cari kata kunci "backend" | Data ditemukan, muncul "Ditemukan 1 data." | Baris "Magang Backend" tampil, lalu "Ditemukan 1 data." (lihat Output 3) | Berhasil | Pencarian tidak peka huruf besar/kecil |
| 4 | Menu 4, cari kata kunci "ccc" | Muncul "Tidak ada yang cocok." | "Tidak ada yang cocok." (lihat Output 4) | Berhasil | |
| 5 | Input 3 data urutan acak (deadline +18, +3, +11 hari), lalu menu 8 urut deadline | Urutan menjadi +3, +11, +18 | Urutan tampil B-dekat, C-tengah, A-jauh (lihat Output 5) | Berhasil | |
| 6 | Menu diisi "12" lalu "abc" | Muncul pesan "Masukkan angka 0-9", program tetap jalan | Pesan "Input tidak valid. Masukkan angka 0-9." muncul 2 kali, menu tampil lagi (lihat Output 6) | Berhasil | |
| 7 | Isi tanggal 31 Februari | Ditolak dengan "Tanggal tidak valid untuk bulan tersebut", diminta ulang | "Tanggal tidak valid untuk bulan tersebut. Ulangi." lalu tahun, bulan, tanggal diminta lagi (lihat Output 7) | Berhasil | Validasi kabisat ikut diuji |
| 8 | Deadline besok | Label KRITIS (1h) | Kolom sisa waktu menampilkan "KRITIS (1h)" (lihat Output 8) | Berhasil | |
| 9 | Tambah data, keluar (0), jalankan lagi, menu 2 | Data tadi masih ada | Data muncul kembali dari `deadlineradar.txt`, tampil di radar dan daftar (lihat Output 9) | Berhasil | |

## Output program

Output dipotong: tampilan menu utama diringkas menjadi `[... menu utama ...]` agar tidak panjang.

**Output 1: alur normal**
```text
[... menu utama ...]
Pilih menu (0-9) : 1

== Tambah Lamaran Baru ==
  Jenis (1=Magang, 2=Beasiswa) : 1
  Posisi / nama program        : Magang Backend
  Perusahaan / penyelenggara   : PT ALTO Network
  Tahun deadline (mis. 2026)  : 2026
  Bulan deadline (1-12)       : 12
  Tanggal deadline            : 21
  Catatan (boleh kosong)       : 

Berhasil ditambahkan dengan ID 1.

[... menu utama ...]
Pilih menu (0-9) : 2

== Daftar Semua Lamaran ==
====================================================================================================
ID   Jenis     Posisi/Program         Instansi           Deadline    Status         Sisa Waktu
----------------------------------------------------------------------------------------------------
1    Magang    Magang Backend         PT ALTO Network    21-12-2026  Belum Daftar   13 hari
====================================================================================================
Total: 1 lamaran

[... menu utama ...]
Pilih menu (0-9) : 0

Data tersimpan. Semoga semua lamaranmu lolos!
```

**Output 2: belum ada data**
```text
[... menu utama ...]
Pilih menu (0-9) : 2

== Daftar Semua Lamaran ==
Belum ada data.

[... menu utama ...]
Pilih menu (0-9) : 9

== Statistik ==
Belum ada data.

[... menu utama ...]
Pilih menu (0-9) : 0

Data tersimpan. Semoga semua lamaranmu lolos!
```

**Output 3: cari ditemukan**
```text
[... menu utama ...]
Pilih menu (0-9) : 4

== Cari Lamaran ==
  Kata kunci (posisi/instansi) : backend
====================================================================================================
ID   Jenis     Posisi/Program         Instansi           Deadline    Status         Sisa Waktu
----------------------------------------------------------------------------------------------------
1    Magang    Magang Backend         PT ALTO Network    21-12-2026  Belum Daftar   13 hari
====================================================================================================
Ditemukan 1 data.
```

**Output 4: cari tidak ditemukan**
```text
[... menu utama ...]
Pilih menu (0-9) : 4

== Cari Lamaran ==
  Kata kunci (posisi/instansi) : ccc
Tidak ada yang cocok.
```

**Output 5: pengurutan dari urutan acak** (setelah menambah A-jauh, B-dekat, C-tengah)
```text
[... menu utama ...]
Pilih menu (0-9) : 8

== Urutkan Data ==
  1. Deadline terdekat
  2. Nama instansi (A-Z)
  Pilih (1-2) : 1
Data berhasil diurutkan.

== Daftar Semua Lamaran ==
====================================================================================================
ID   Jenis     Posisi/Program         Instansi           Deadline    Status         Sisa Waktu
----------------------------------------------------------------------------------------------------
2    Magang    B-dekat                X                  11-12-2026  Belum Daftar   KRITIS (3h)
3    Magang    C-tengah               X                  19-12-2026  Belum Daftar   11 hari
1    Magang    A-jauh                 X                  26-12-2026  Belum Daftar   18 hari
====================================================================================================
Total: 3 lamaran
```

**Output 6: validasi menu**
```text
[... menu utama ...]
Pilih menu (0-9) : 12
  Input tidak valid. Masukkan angka 0-9.
Pilih menu (0-9) : abc
  Input tidak valid. Masukkan angka 0-9.
Pilih menu (0-9) : 0

Data tersimpan. Semoga semua lamaranmu lolos!
```

**Output 7: validasi tanggal 31 Februari**
```text
== Tambah Lamaran Baru ==
  Jenis (1=Magang, 2=Beasiswa) : 1
  Posisi / nama program        : N
  Perusahaan / penyelenggara   : I
  Tahun deadline (mis. 2026)  : 2027
  Bulan deadline (1-12)       : 2
  Tanggal deadline            : 31
  Tanggal tidak valid untuk bulan tersebut. Ulangi.
  Tahun deadline (mis. 2026)  : 2026
  Bulan deadline (1-12)       : 12
  Tanggal deadline            : 21
  Catatan (boleh kosong)       : 

Berhasil ditambahkan dengan ID 1.
```

**Output 8: label KRITIS**
```text
[... menu utama ...]
Pilih menu (0-9) : 2

== Daftar Semua Lamaran ==
====================================================================================================
ID   Jenis     Posisi/Program         Instansi           Deadline    Status         Sisa Waktu
----------------------------------------------------------------------------------------------------
1    Magang    Besok                  Instansi           09-12-2026  Belum Daftar   KRITIS (1h)
====================================================================================================
Total: 1 lamaran
```

**Output 9: penyimpanan antar sesi**

Sesi 1: tambah data lalu keluar.
```text
Berhasil ditambahkan dengan ID 1.

[... menu utama ...]
Pilih menu (0-9) : 0

Data tersimpan. Semoga semua lamaranmu lolos!
```

Sesi 2: jalankan program lagi, lalu lihat semua data.
```text
== RADAR DEADLINE (<= 14 hari & belum selesai) ==
====================================================================================================
ID   Jenis     Posisi/Program         Instansi           Deadline    Status         Sisa Waktu
----------------------------------------------------------------------------------------------------
1    Magang    Magang Backend         PT ALTO Network    21-12-2026  Belum Daftar   13 hari
====================================================================================================

[... menu utama ...]
Pilih menu (0-9) : 2

== Daftar Semua Lamaran ==
====================================================================================================
ID   Jenis     Posisi/Program         Instansi           Deadline    Status         Sisa Waktu
----------------------------------------------------------------------------------------------------
1    Magang    Magang Backend         PT ALTO Network    21-12-2026  Belum Daftar   13 hari
====================================================================================================
Total: 1 lamaran
```