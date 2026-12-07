# Pengujian

| No. | Skenario / input | Hasil diharapkan | Hasil aktual | Status | Catatan |
|---|---|---|---|---|---|
| 1 | Alur normal: menu 1, jenis Magang, nama "Magang Backend", instansi "PT ALTO Network", deadline 13 hari lagi, lalu menu 2 | Data tersimpan dengan ID 1, tampil di daftar dengan status Belum Daftar dan sisa 13 hari | Sama dengan harapan | Berhasil | |
| 2 | Menu 2 dan menu 9 saat belum ada data | Muncul "Belum ada data." tanpa error | Muncul 2 kali, program tidak crash | Berhasil | |
| 3 | Menu 4, cari kata kunci "backend" | Data ditemukan, muncul "Ditemukan 1 data." | Sama dengan harapan | Berhasil | Pencarian tidak peka huruf besar/kecil |
| 4 | Menu 4, cari kata kunci "ccc" | Muncul "Tidak ada yang cocok." | Sama dengan harapan | Berhasil | |
| 5 | Input 3 data urutan acak (deadline +18, +3, +11 hari), lalu menu 8 urut deadline | Urutan menjadi +3, +11, +18 | B-dekat, C-tengah, A-jauh | Berhasil | |
| 6 | Menu diisi "12" lalu "abc" | Muncul pesan "Masukkan angka 0-9", program tetap jalan | Pesan muncul 2 kali, menu tampil lagi | Berhasil | |
| 7 | Isi tanggal 31 Februari | Ditolak dengan "Tanggal tidak valid untuk bulan tersebut", diminta ulang | Sama dengan harapan | Berhasil | Validasi kabisat ikut diuji |
| 8 | Deadline besok | Label KRITIS (1h) | Label KRITIS (1h) | Berhasil | |
| 9 | Tambah data, keluar (0), jalankan lagi, menu 2 | Data tadi masih ada | Data muncul kembali dari `deadlineradar.txt` | Berhasil | |
| 10 | Tekan Ctrl+D saat program meminta nama di menu Tambah | Program menutup diri dengan rapi | Program macet terus (harus dihentikan paksa) | Gagal (kode awal) | Setelah `bacaTeks` diperbaiki: Berhasil |

## Kegagalan dan dugaan penyebab

9 berhasil dan 1 gagal.

Kasus 10 gagal pada kode awal. 
Dugaan penyebabnya: `bacaTeks` tidak memeriksa apakah `fgets` mengembalikan NULL (input berakhir). Perulangan nama dan instansi terus mengulang karena isinya selalu kosong. 