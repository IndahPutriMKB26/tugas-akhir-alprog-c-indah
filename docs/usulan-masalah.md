## 1. Masalah
Banyak orang yang mengincar beasiswa dan magang, mulai dari pelajar, mahasiswa, sampai pekerja, yang mengikuti banyak info peluang sekaligus. Infonya datang dari berbagai sumber, seperti media sosial atau platform digital. Sedangkan setiap peluang punya deadline dan tahapan yang berbeda-beda. Tanpa catatan yang terkelola, akan banyak deadline yang sering terlupa dan baru disadari saat waktunya sudah mepet, bahkan ada yang benar-benar terlewat.

## 2. Pengguna
Pengguna DeadlineRadar adalah siapapun yang sedang mengincar beasiswa dan magang, mulai dari pelajar SMA/SMK, mahasiswa, fresh graduate, hingga pekerja, yang terutama memantau beberapa peluang sekaligus dengan deadline yang berbeda-beda.

## 3. Bukti Konteks
Saya menyebarkan survei Google Form dan mendapat 10 responden, yang bukan hanya terdiri dari mahasiswa saja. Sebanyak 70% responden pernah terlewat deadline beasiswa ataupun magang. Di antara responden yang pernah terlewat, penyebab pertama adalah lupa dan kebiasaan waktu untuk menyiapkan berkas.

## 4. Solusi
DeadlineRadar adalah program terminal berbahasa C bertugas untuk mencatat peluang beasiswa dan magang beserta deadline dan status pendaftarannya. Program ini menampilkan radar deadline terdekat saat dibuka, memberi label urgensi (KRITIS, Mendesak, TERLEWAT), dan menyimpan data ke file. Dengan begitu pengguna bisa melihat peluang mana yang harus diurus terlebih dulu.

## 5. Batasan
1. Program ini berbasis terminal dan tidak bisa mengirim notifikasi secara otomatis.
2. Program hanya mencatat, tidak mencari info peluang, sehingga tidak menjawab masalah "tidak tahu infonya".
3. Fokus pada beasiswa dan magang, dengan kapasitas 200 data yang disimpan di file teks.

## 6. Rencana Data
1. Data disimpan dalam array of struct `Lamaran`, max 200 data.
2. Tiap data berisi id, jenis (magang atau beasiswa), nama peluang, instansi, deadline (struct `Tanggal` berisi hari, bulan, tahun), status (Belum Daftar, Sudah Daftar, Proses Seleksi, Diterima, Ditolak), dan catatan.
3. Seluruh data disimpan di file, satu data satu baris.

## 7. Rencana Sorting
1. Insertion sort untuk radar deadline terdekat.
2. Bubble sort untuk menu urutkan (deadline atau instansi).

## 8. Rencana Searching
Linear search dipakai berdasarkan kata kunci nama atau instansi, dan berdasarkan ID.