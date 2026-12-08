# Laporan Akhir: Deadliner, Pelacak Deadline Beasiswa dan Magang

## 1. Analisis masalah
Banyak orang mengikuti info beasiswa dan magang sekaligus. Infonya datang dari berbagai tempat, dan tiap peluang punya deadline dan tahapan yang berbeda. Karena tidak dicatat di satu tempat, ada deadline yang terlewat atau baru diingat saat waktunya sudah mepet. 
Pengguna yang dituju adalah siapa saja yang sedang mencari atau mendaftar beasiswa dan magang, tidak terbatas pada mahasiswa. 

## 2. Bukti empathize
Aku menyebarkan survei Google Form dan mendapat **10 responden** dari berbagai kalangan. Temuan utama:
- **70%** responden pernah terlewat deadline beasiswa atau magang.
- **80%** responden mencatat deadline pada notes Hp.
- **85,7** responden kesulitan mengurus peluang mana dulu yang harus diurus.
Dari temuan ini, kebutuhan utamanya adalah satu tempat pencatatan yang menunjukkan deadline mana yang paling dekat.

## 3. Solusi dan batasan
**Solusi.** DeadlineRadar adalah program terminal berbahasa C yang:
- mencatat lamaran (jenis, nama, instansi, deadline, status, catatan);
- menampilkan **radar** deadline kurang dari atau sama dengan 14 hari;
- memberi label urgensi: KRITIS (maksimal 3 hari), Mendesak (maksimal 7 hari), HARI INI, TERLEWAT;
- mencari, mengurutkan, mengubah, menghapus, dan menampilkan statistik;
- menyimpan data ke file teks agar tidak hilang saat program ditutup.
**Batasan.**
1. Program ini berbasis terminal dan tidak bisa mengirim notifikasi secara otomatis.
2. Program hanya mencatat, tidak mencari info peluang, sehingga tidak menjawab masalah "tidak tahu infonya".
3. Fokus pada beasiswa dan magang, dengan kapasitas 200 data yang disimpan di file teks.

## 4. Algoritma
Saat dimulai, program memuat data dari `deadlineradar.txt` (`muatFile`) dan menampilkan **radar**, yaitu lamaran yang belum selesai dengan deadline kurang dari atau sama dengan 14 hari. Setelah itu menu tampil berulang sampai pengguna memilih 0. Setiap perubahan data (tambah, ubah status, edit, hapus, urutkan) langsung disimpan lewat `simpanFile`.

**Validasi input.** Input angka dibaca dengan `fgets` lalu diubah dengan `strtol`. Input valid hanya jika berupa angka dan berada dalam rentang; jika tidak, pesan kesalahan muncul dan input diminta ulang. `bacaTanggal` juga memeriksa jumlah hari tiap bulan, termasuk tahun kabisat, sehingga 31 Februari ditolak.

**Sisa waktu.** `sisaHari` mengubah tanggal hari ini dan deadline menjadi detik dengan `mktime`, lalu selisihnya dibagi 86400. `labelUrgensi` memakai hasilnya untuk menentukan label: HARI INI, KRITIS (1-3 hari), Mendesak (4-7 hari), TERLEWAT, atau SELESAI.

**Pengurutan dan pencarian.** Radar mengurutkan array indeks `idx[]` dengan insertion sort berdasarkan deadline terdekat. Menu urutkan memakai bubble sort (deadline atau nama instansi). `cariLamaran` mengubah teks menjadi huruf kecil lalu memeriksa nama dan instansi satu per satu dengan `strstr` (linear search).

## 5. Rancangan data
1. Data disimpan dalam array of struct `Lamaran`, max 200 data.
2. Tiap data berisi id, jenis (magang atau beasiswa), nama peluang, instansi, deadline (struct `Tanggal` berisi hari, bulan, tahun), status (Belum Daftar, Sudah Daftar, Proses Seleksi, Diterima, Ditolak), dan catatan.
3. Seluruh data disimpan di file, satu data satu baris.

| Struct | Field |
|---|---|
| `Tanggal` | hari, bulan, tahun (int) |
| `Lamaran` | id, jenis (1 Magang, 2 Beasiswa), nama[100], instansi[100], deadline (`Tanggal`), status (0-4), catatan[200] |
Variabel global: `jumlah` (data terisi) dan `idBerikut` (ID otomatis). Format file: `id|jenis|nama|instansi|hari|bulan|tahun|status|catatan`.

## 6. Pembagian fungsi
| Fungsi (1) | Fungsi (2) |
|---|---|
| 1. `bacaTeks`: baca teks satu baris | 14. `cariIndeksById`: linear search berdasarkan ID |
| 2. `bacaInt`: baca angka dengan validasi rentang | 15. `simpanFile`: simpan data ke file |
| 3. `bacaTanggal`: baca tanggal sampai valid | 16. `muatFile`: baca data dari file |
| 4. `tekanEnter`: tahan layar sampai Enter | 17. `tambahLamaran`: tambah data baru |
| 5. `kabisat`: tentukan tahun kabisat | 18. `tampilSemua`: tampilkan semua data |
| 6. `hariDalamBulan`: jumlah hari dalam bulan | 19. `tampilRadar`: deadline ≤ 14 hari, insertion sort |
| 7. `sisaHari`: hitung sisa hari ke deadline | 20. `cariLamaran`: linear search kata kunci |
| 8. `kunciTanggal`: ubah tanggal jadi angka | 21. `ubahStatus`: ubah status lamaran |
| 9. `labelUrgensi`: tentukan label KRITIS, Mendesak, TERLEWAT | 22. `editLamaran`: edit data lamaran |
| 10. `headerTabel`: cetak judul kolom | 23. `hapusLamaran`: hapus data lamaran |
| 11. `barisTabel`: cetak satu baris data | 24. `urutkanData`: bubble sort (deadline/instansi) |
| 12. `garis`: cetak garis pemisah | 25. `tampilStatistik`: rekap jenis, status, mendesak, terlewat |
| 13. `tampilMenu`: cetak menu utama | |

## 7. Pemilihan algoritma sorting dan searching
- **Insertion sort** untuk radar deadline terdekat.
-  **Bubble sort** untuk menu urutkan (deadline atau instansi).
- **Linear search** dipakai berdasarkan kata kunci nama atau instansi, dan berdasarkan ID.
-	
## 8. Pengujian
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

##  9.Batasan
- Program berbasis terminal, sehingga tidak ada notifikasi atau pengingat otomatis. Pengguna harus membuka program untuk melihat deadline.
- Kapasitas data 200 lamaran. Jika penuh, program menolak tambahan data.
- Data disimpan di file teks `deadlineradar.txt` dengan pemisah `|`, sehingga tanda `|` pada input diganti `-`.
- Tanggal hari ini diambil dari jam komputer. Jika jam komputer salah, sisa hari dan label urgensi ikut salah.
- Fokus pada lamaran beasiswa dan magang, tanpa fitur lain seperti unggah dokumen atau tautan pendaftaran.
