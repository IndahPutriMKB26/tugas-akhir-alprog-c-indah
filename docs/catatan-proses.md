# Catatan Proses

## Entri 1: Tahap 1, Menentukan masalah dan survei
- **Tanggal/tahap:** 30 November 2026, Tahap 1
- **Pekerjaan:** Menyusun survei Google Form tentang kebiasaan memantau deadline beasiswa dan magang, lalu menyebarkannya. Terkumpul 10 responden dari berbagai kalangan.
- **Kendala/keputusan:** Judul dan pertanyaan survei awalnya kurang nyambung dengan programku, dan kata "mahasiswa" membatasi responden. Aku mengubahnya agar mencakup semua kalangan dan sesuai dengan fitur Deadliner.
- **Perubahan:** Dari survei, 70% responden pernah terlewat deadline, sehingga program difokuskan pada pencatatan deadline dan label urgensi.

## Entri 2: Tahap 2, Flowchart dan rancangan
- **Tanggal/tahap:**  1 Desember 2026, Tahap 2
- **Pekerjaan:** Merancang struct `Tanggal` dan `Lamaran`, daftar fungsi, pseudocode, dan flowchart di draw.io.
- **Kendala/keputusan:** Bentuk simbol flowchart sempat salah: pesan output (misalnya "Pesan penuh") memakai persegi panjang, padahal seharusnya jajar genjang, dan "Selesai" terpasang di jalur yang salah.
- **Perubahan:** Pesan output kuubah menjadi jajar genjang dan "Selesai" kupasang hanya pada cabang Keluar.

## Entri 3: Tahap 2, Kode non final
- **Tanggal/tahap:** 3 Desember 2026, Tahap 2
- **Kendala/keputusan:** Pada versi non-final, fitur pencarian lamaran masih membedakan huruf besar dan huruf kecil. Data instansi tersimpan sebagai "Telkom", tetapi pencarian dengan kata kunci "telkom" menampilkan "Tidak ada yang cocok".
- **Perubahan:** Kata kunci serta salinan nama posisi dan instansi diubah menjadi huruf kecil dengan tolower sebelum dibandingkan. Data asli tidak berubah.

## Entri 4: Tahap 3, Pengujian dan perbaikan bug input
- **Tanggal/tahap:** 4 Desember 2026, Tahap 3
- **Pekerjaan:** Menjalankan kasus uji, termasuk input yang tidak biasa.