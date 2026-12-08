## 1. Flowchart
[Flowchart](https://drive.google.com/file/d/1keqYqSjbBOqlc4Yadht083K3Ulk_Yj8N/view?usp=sharing)

## 2. Rancangan struct

`Tanggal`
- `hari`, `bulan`, `tahun` (int)

`Lamaran`
- `id` (int): nomor otomatis
- `jenis` (int): 1 = Magang, 2 = Beasiswa
- `nama` (char[100]): posisi atau nama program
- `instansi` (char[100]): perusahaan atau penyelenggara
- `deadline` (Tanggal)
- `status` (int): 0 Belum Daftar, 1 Sudah Daftar, 2 Proses Seleksi, 3 Diterima, 4 Ditolak
- `catatan` (char[200])

## 3. Daftar fungsi

| No | Fungsi | Tugas |
|---|---|---|
| 1 | `bacaInt` | Baca angka dengan validasi rentang |
| 2 | `bacaTeks` | Baca teks satu baris dengan validasi |
| 3 | `bacaTanggal` | Baca tahun, bulan, hari sampai tanggal valid |
| 4 | `tekanEnter` | Menahan layar sampai pengguna menekan Enter |
| 5 | `kabisat` | Menentukan tahun kabisat |
| 6 | `hariDalamBulan` | Jumlah hari dalam bulan tertentu |
| 7 | `sisaHari` | Hitung sisa hari dari hari ini ke deadline |
| 8 | `kunciTanggal` | Ubah tanggal jadi angka agar mudah dibandingkan |
| 9 | `labelUrgensi` | Tentukan label KRITIS, Mendesak, TERLEWAT, dan seterusnya |
| 10 | `headerTabel` | Cetak judul kolom tabel |
| 11 | `barisTabel` | Cetak satu baris data |
| 12 | `garis` | Cetak garis pemisah |
| 13 | `tampilMenu` | Cetak menu utama |
| 14 | `cariIndeksById` | Linear search berdasarkan ID |
| 15 | `simpanFile` | Simpan data ke file |
| 16 | `muatFile` | Baca data dari file |
| 17 | `tambahLamaran` | Tambah data baru |
| 18 | `tampilSemua` | Tampilkan semua data |
| 19 | `tampilRadar` | Saring deadline ≤ 14 hari, urutkan dengan insertion sort |
| 20 | `cariLamaran` | Linear search kata kunci |
| 21 | `ubahStatus` | Ubah status lamaran |
| 22 | `editLamaran` | Edit data lamaran |
| 23 | `hapusLamaran` | Hapus data lamaran |
| 24 | `urutkanData` | Bubble sort (deadline atau instansi) |
| 25 | `tampilStatistik` | Rekap per jenis, status, mendesak, terlewat |

## 4. Kode Non Final 
