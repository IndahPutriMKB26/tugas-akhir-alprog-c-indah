# DeadlineRadar: Pelacak Deadline Beasiswa dan Magang

**Nama:** [Indah  Putri Ramadhani] | **NIM:** [2602659] | **Kelas:** [MKB 1A]
**Mata kuliah:** Algoritma dan Pemrograman 

## Ringkasan masalah, calon pengguna, solusi, dan batasan
**Masalah.** Banyak orang mengikuti info beasiswa dan magang sekaligus. Infonya datang dari berbagai tempat, dan tiap peluang punya deadline dan tahapan yang berbeda. Karena tidak dicatat di satu tempat, ada deadline yang terlewat atau baru diingat saat waktunya sudah mepet. Dari survei Google Form ke 10 responden, 70% pernah terlewat deadline.

**Calon pengguna.** Siapa saja yang sedang mencari atau mendaftar beasiswa dan magang, tidak terbatas pada mahasiswa.

**Solusi.** Program terminal berbahasa C yang mencatat lamaran, menampilkan radar deadline (≤ 14 hari), memberi label urgensi (KRITIS, Mendesak, TERLEWAT), dan menyimpan data ke file teks.

**Batasan.** Berbasis terminal tanpa notifikasi otomatis, kapasitas 200 data, dan data disimpan di file teks dengan pemisah `|`.

## Daftar fitur dan pemetaan konsep
Semua kode ada di `src/main.c`.

| Fitur / konsep | Fungsi | Lokasi (baris) |
|---|---|---|
| Array of struct dan struct bersarang | `Tanggal`, `Lamaran`, `data[MAX_DATA]` | 16-42 |
| Menu berulang | `main`, `tampilMenu` | 461, 482 |
| Tambah data (cek kapasitas) | `tambahLamaran` | 232 |
| Lihat semua data (cek data kosong) | `tampilSemua` | 259 |
| Radar deadline dengan **insertion sort** | `tampilRadar` | 275 |
| **Searching** kata kunci (linear search, `strstr`) | `cariLamaran` | 309 |
| **Searching** berdasarkan ID (linear search) | `cariIndeksById` | 180 |
| **Sorting** deadline atau instansi (bubble sort) | `urutkanData` | 402 |
| Ubah status, edit, hapus | `ubahStatus`, `editLamaran`, `hapusLamaran` | 334, 351, 381 |
| Statistik | `tampilStatistik` | 432 |
| Validasi input angka dan teks | `bacaInt`, `bacaTeks` | 64, 48 |
| Validasi tanggal (termasuk kabisat) | `bacaTanggal`, `kabisat`, `hariDalamBulan` | 108, 95, 100 |
| Hitung sisa hari dan label urgensi | `sisaHari`, `labelUrgensi` | 123, 145 |
| Simpan dan muat file | `simpanFile`, `muatFile` | 190, 209 |
| Tampilan tabel | `headerTabel`, `barisTabel`, `garis` | 160, 169, 87 |

## Lingkungan pengujian, kompilasi, dan cara menjalankan
**Lingkungan.** [Windows 11 dengan GCC (MinGW) di VS Code]. Program juga diuji dengan GCC 13.3 di Linux.

**Kompilasi.**
```
gcc -Wall -Wextra -o deadliner src/main.c
```

**Menjalankan.**
```
./deadliner        (Windows: deadliner.exe)
```

**Contoh penggunaan.**
```
Pilih menu (0-9) : 1
  Jenis (1=Magang, 2=Beasiswa) : 1
  Posisi / nama program        : Magang Backend
  Perusahaan / penyelenggara   : PT ALTO Network
  Tahun deadline (mis. 2026)  : 2026
  Bulan deadline (1-12)       : 12
  Tanggal deadline            : 21
  Catatan (boleh kosong)       :

Berhasil ditambahkan dengan ID 1.
```
Data contoh siap pakai ada di `data/contoh-data.txt`. Salin ke `deadlineradar.txt` di folder yang sama dengan program agar langsung terbaca.

## Dokumen
- Usulan masalah: [usulan-masalah.md`]
-Rancangan [Flowchart](https://drive.google.com/file/d/1keqYqSjbBOqlc4Yadht083K3Ulk_Yj8N/view?usp=sharing)
- Laporan: [laporan.md`]
- Pengujian: [pengujian.md`]
- Catatan proses: [catatan-proses.md`]
- Pernyataan penggunaan AI: [penggunaan-ai.md`]

## Video presentasi
(https://youtu.be/6kAShl7-fHU?si=CYeG61rcSNHqCilK)

## Keterbatasan program dan sumber
**Keterbatasan.** Tidak ada notifikasi otomatis, kapasitas 200 data, tanggal hari ini bergantung pada jam komputer, dan algoritma sorting cocok untuk data kecil.

**Sumber pustaka dan kode.** 
1. *Cara menghubungkan Vscode dengan Github:* (https://youtu.be/9u4KvXW--rQ?si=TIPC-3pmeYFtkXCe)
2. *Looping di Bahasa Pemograman C:* (https://youtu.be/HhrhtYaUrz8?si=DIpxFJ5s8fIVE0tt)
3. *Percabangan di Bahasa C:* (https://youtu.be/-44vR7mTOWw?si=DO9iD-aUvr8mov9f)
4. *Fungsi pada Bahasa C:* (https://youtu.be/o3nr-doBVzQ?si=Azr6CFcpeQY2E3dr)
5. *Sorting pada bahasa C:* (https://youtu.be/CIl-qRH7-5I?si=LuLu_O0Tniz2PasR)
6. *Array pada Bahasa C:* (https://youtu.be/qGBkpkw1kgk?si=CgwwOuD4niAPP2U4)
7. *Struct data pada Bahasa C:* (https://youtu.be/S8q1RMvxf3o?si=aeQK87mZ-XD6j6Ug)
8. *Prepocessor dan Macro pada Bahasa C:* (https://youtu.be/cmGq62c1Ceg?si=N9HUno9fIdpnQO3e)

