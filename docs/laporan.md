# Laporan Akhir: DeadlineRadar-Pelacak Deadline Beasiswa dan Magang


## 1. Analisis masalah
Banyak orang mengikuti info beasiswa dan magang sekaligus. Infonya datang dari berbagai tempat, dan tiap peluang punya deadline dan tahapan yang berbeda. Karena tidak dicatat di satu tempat, ada deadline yang terlewat atau baru diingat saat waktunya sudah mepet. [Tambahkan satu contoh nyata dari pengalamanmu atau temanmu.]

Pengguna yang dituju adalah siapa saja yang sedang mencari atau mendaftar beasiswa dan magang, tidak terbatas pada mahasiswa. [Tambahkan gambaran singkat: seberapa sering mendaftar, berapa peluang yang dipantau sekaligus.]

## 2. Bukti empathize
Aku menyebarkan survei Google Form dan mendapat **10 responden** dari berbagai kalangan. Temuan utama:
- **70%** responden pernah terlewat deadline beasiswa atau magang.
- [temuan 2 dari hasil surveimu, dalam persen]
- [temuan 3 dari hasil surveimu, dalam persen]

Dari temuan ini, kebutuhan utamanya adalah satu tempat pencatatan yang menunjukkan deadline mana yang paling dekat.

## 3. Solusi dan batasan
**Solusi.** Deadliner adalah program terminal berbahasa C yang:
- mencatat lamaran (jenis, nama, instansi, deadline, status, catatan);
- menampilkan **radar** deadline kurang dari atau sama dengan 14 hari;
- memberi label urgensi: KRITIS (maksimal 3 hari), Mendesak (maksimal 7 hari), HARI INI, TERLEWAT;
- mencari, mengurutkan, mengubah, menghapus, dan menampilkan statistik;
- menyimpan data ke file teks agar tidak hilang saat program ditutup.

**Batasan.**
- Berbasis terminal, tanpa notifikasi otomatis.
- Kapasitas 200 data.
- Tanggal hari ini diambil dari jam komputer.
- Penyimpanan di file teks dengan pemisah `|`, sehingga tanda `|` pada input diganti `-`.

## 4. Algoritma
Alur utama: muat data dari file, tampilkan radar jika ada data, lalu menu berulang sampai pengguna memilih 0. Tiap perubahan data langsung disimpan ke file. Flowchart lengkap ada di `docs/flowchart.png` dan pseudocode di `docs/pseudocode.md`.

Alur validasi input: program membaca satu baris dengan `fgets`, lalu mengubahnya dengan `strtol`. Jika bukan angka atau di luar rentang, pesan kesalahan ditampilkan dan input diminta ulang.

## 5. Rancangan data
`Tanggal` (hari, bulan, tahun) tersarang di dalam `Lamaran`. Data disimpan dalam array `data[200]` bertipe `Lamaran`.

| Struct | Field |
|---|---|
| `Tanggal` | hari, bulan, tahun (int) |
| `Lamaran` | id, jenis (1 Magang, 2 Beasiswa), nama[100], instansi[100], deadline (`Tanggal`), status (0-4), catatan[200] |

Variabel global: `jumlah` (data terisi) dan `idBerikut` (ID otomatis). Format file: `id|jenis|nama|instansi|hari|bulan|tahun|status|catatan`.

## 6. Pembagian fungsi
| Kelompok | Fungsi |
|---|---|
| Input dan validasi | `bacaTeks`, `bacaInt`, `bacaTanggal`, `tekanEnter` |
| Tanggal | `kabisat`, `hariDalamBulan`, `sisaHari`, `kunciTanggal` |
| Pengolahan | `labelUrgensi`, `tampilStatistik` |
| Tampilan | `garis`, `headerTabel`, `barisTabel`, `tampilMenu` |
| File | `simpanFile`, `muatFile` |
| Fitur menu | `tambahLamaran`, `tampilSemua`, `tampilRadar`, `cariLamaran`, `ubahStatus`, `editLamaran`, `hapusLamaran`, `urutkanData` |
| Pencarian ID | `cariIndeksById` |

## 7. Pemilihan algoritma sorting dan searching
- **Insertion sort (radar).** Dipakai pada array indeks `idx[]`, jadi yang digeser hanya angka indeks, bukan seluruh struct. Data radar umumnya sedikit, dan algoritmanya sederhana. [Tambahkan alasanmu.]
- **Bubble sort (menu urutkan).** Mengurutkan berdasarkan deadline atau nama instansi (A-Z) dengan menukar pasangan bersebelahan. Cukup untuk maksimal 200 data. [Tambahkan alasanmu.]
- **Linear search.** Untuk cari kata kunci di nama dan instansi (`strstr`, tidak peka huruf besar/kecil) dan untuk cari berdasarkan ID. Data tidak terurut menurut nama dan jumlahnya kecil, jadi pencarian biner tidak diperlukan. [Tambahkan alasanmu.]

## 8. Pengujian
Total 10 kasus uji (tabel lengkap di `docs/pengujian.md`): alur normal, data kosong, cari ketemu, cari tidak ketemu, urut dari data acak, validasi menu, validasi tanggal tidak valid, label KRITIS, penyimpanan antar sesi, dan input berakhir di menu Tambah.

**Hasil:** [isi sesuai uji yang kamu jalankan sendiri]. Pada kode awal, 9 kasus berhasil dan 1 gagal.

**Kegagalan.** Kasus 10 (Ctrl+D di menu Tambah) membuat program macet. Dugaan penyebab: `bacaTeks` tidak menangani `fgets` yang mengembalikan NULL, sehingga perulangan nama dan instansi tidak pernah berhenti. Perbaikan: jika `fgets` NULL, data disimpan lalu program keluar; input yang lebih panjang dari buffer juga dibuang. Setelah perbaikan, 10 dari 10 kasus berhasil. [Sesuaikan dengan kondisi kodemu yang sebenarnya.]

## 9. Kesimpulan dan batasan
Deadliner mencatat dan mengurutkan deadline sehingga yang paling dekat langsung terlihat. Pengembangan berikutnya yang mungkin: notifikasi, antarmuka grafis, dan pengingat otomatis. [Tambahkan refleksimu: apa yang paling sulit dan apa yang kamu pelajari.]

## Lampiran
- Flowchart dan pseudocode: `docs/`
- Catatan proses: `docs/catatan-proses.md`
- Pernyataan penggunaan AI: `docs/penggunaan-ai.md`