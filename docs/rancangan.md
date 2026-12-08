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

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <ctype.h>

#define MAX_DATA    200
#define MAX_NAMA    100
#define MAX_CATATAN 200
#define NAMA_FILE   "deadlineradar.txt"
#define BATAS_RADAR 14   
typedef struct {
    int hari, bulan, tahun;
} Tanggal;

typedef struct {
    int     id;
    int     jenis;                  
    char    nama[MAX_NAMA];         
    char    instansi[MAX_NAMA];    
    Tanggal deadline;
    int     status;                 
    char    catatan[MAX_CATATAN];
} Lamaran;

static const char *STATUS[] = {
    "Belum Daftar", "Sudah Daftar", "Proses Seleksi", "Diterima", "Ditolak"
};
#define JUMLAH_STATUS 5

static Lamaran data[MAX_DATA];
static int jumlah = 0;
static int idBerikut = 1;

static void bacaTeks(const char *prompt, char *buf, int ukuran) {
    printf("%s", prompt);
    if (fgets(buf, ukuran, stdin) == NULL) {
        buf[0] = '\0';
        return;
    }
    buf[strcspn(buf, "\r\n")] = '\0';
    for (char *p = buf; *p; p++)
        if (*p == '|') *p = '-';
}
static int bacaInt(const char *prompt, int min, int max) {
    char buf[64];
    char *akhir;
    long nilai;
    for (;;) {
        printf("%s", prompt);
        if (fgets(buf, sizeof buf, stdin) == NULL) return min;
        nilai = strtol(buf, &akhir, 10);
        if (akhir != buf && (*akhir == '\n' || *akhir == '\0') &&
            nilai >= min && nilai <= max)
            return (int)nilai;
        printf("  Input tidak valid. Masukkan angka %d-%d.\n", min, max);
    }
}

static void tekanEnter(void) {
    char buf[16];
    printf("\nTekan Enter untuk melanjutkan...");
    fgets(buf, sizeof buf, stdin);
}

static void garis(char c, int n) {
    for (int i = 0; i < n; i++) putchar(c);
    putchar('\n');
}

static int kabisat(int th) {
    return (th % 4 == 0 && th % 100 != 0) || (th % 400 == 0);
}

static int hariDalamBulan(int bln, int th) {
    static const int h[] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    if (bln == 2 && kabisat(th)) return 29;
    return h[bln - 1];
}

static Tanggal bacaTanggal(void) {
    Tanggal t;
    for (;;) {
        t.tahun = bacaInt("  Tahun deadline (mis. 2026)  : ", 2000, 2100);
        t.bulan = bacaInt("  Bulan deadline (1-12)       : ", 1, 12);
        t.hari  = bacaInt("  Tanggal deadline            : ", 1, 31);
        if (t.hari <= hariDalamBulan(t.bulan, t.tahun)) return t;
        printf("  Tanggal tidak valid untuk bulan tersebut. Ulangi.\n");
    }
}

static int sisaHari(Tanggal t) {
    time_t sekarang = time(NULL);
    struct tm *lt = localtime(&sekarang);
    struct tm a, b;
    memset(&a, 0, sizeof a);
    memset(&b, 0, sizeof b);
    a.tm_year = lt->tm_year; a.tm_mon = lt->tm_mon; a.tm_mday = lt->tm_mday;
    a.tm_hour = 12; a.tm_isdst = -1;
    b.tm_year = t.tahun - 1900; b.tm_mon = t.bulan - 1; b.tm_mday = t.hari;
    b.tm_hour = 12; b.tm_isdst = -1;
    double selisih = difftime(mktime(&b), mktime(&a)) / 86400.0;
    return (int)(selisih + (selisih >= 0 ? 0.5 : -0.5));
}

static long kunciTanggal(Tanggal t) {
    return (long)t.tahun * 10000L + t.bulan * 100L + t.hari;
}

static const char *labelUrgensi(const Lamaran *l, char *out) {
    int s = sisaHari(l->deadline);
    if (l->status >= 3)      strcpy(out, "SELESAI");
    else if (s < 0 && l->status == 0) strcpy(out, "TERLEWAT");
    else if (s < 0)          strcpy(out, "Lewat");
    else if (s == 0)         strcpy(out, "HARI INI!");
    else if (s <= 3)         sprintf(out, "KRITIS (%dh)", s);
    else if (s <= 7)         sprintf(out, "Mendesak (%dh)", s);
    else                     sprintf(out, "%d hari", s);
    return out;
}

static void headerTabel(void) {
    garis('=', 100);
    printf("%-4s %-9s %-22s %-18s %-11s %-14s %s\n",
           "ID", "Jenis", "Posisi/Program", "Instansi", "Deadline",
           "Status", "Sisa Waktu");
    garis('-', 100);
}

static void barisTabel(const Lamaran *l) {
    char urg[32], tgl[16];
    sprintf(tgl, "%02d-%02d-%04d", l->deadline.hari, l->deadline.bulan,
            l->deadline.tahun);
    printf("%-4d %-9s %-22.22s %-18.18s %-11s %-14s %s\n",
           l->id, l->jenis == 1 ? "Magang" : "Beasiswa", l->nama,
           l->instansi, tgl, STATUS[l->status], labelUrgensi(l, urg));
}

static int cariIndeksById(int id) {
    for (int i = 0; i < jumlah; i++)
        if (data[i].id == id) return i;
    return -1;
}

static void simpanFile(void) {
    FILE *f = fopen(NAMA_FILE, "w");
    if (!f) {
        printf("  Gagal menyimpan ke %s\n", NAMA_FILE);
        return;
    }
    for (int i = 0; i < jumlah; i++) {
        const Lamaran *l = &data[i];
        fprintf(f, "%d|%d|%s|%s|%d|%d|%d|%d|%s\n", l->id, l->jenis, l->nama,
                l->instansi, l->deadline.hari, l->deadline.bulan,
                l->deadline.tahun, l->status, l->catatan);
    }
    fclose(f);
}

static void muatFile(void) {
    FILE *f = fopen(NAMA_FILE, "r");
    char baris[512];
    if (!f) return;
    while (jumlah < MAX_DATA && fgets(baris, sizeof baris, f)) {
        Lamaran l;
        memset(&l, 0, sizeof l);
        int n = sscanf(baris, "%d|%d|%99[^|]|%99[^|]|%d|%d|%d|%d|%199[^\n]",
                       &l.id, &l.jenis, l.nama, l.instansi,
                       &l.deadline.hari, &l.deadline.bulan,
                       &l.deadline.tahun, &l.status, l.catatan);
        if (n >= 8 && l.status >= 0 && l.status < JUMLAH_STATUS) {
            data[jumlah++] = l;
            if (l.id >= idBerikut) idBerikut = l.id + 1;
        }
    }
    fclose(f);
}

static void tambahLamaran(void) {
    if (jumlah >= MAX_DATA) {
        printf("Data penuh (maks %d).\n", MAX_DATA);
        return;
    }
    Lamaran l;
    memset(&l, 0, sizeof l);
    printf("\n== Tambah Lamaran Baru ==\n");
    l.id = idBerikut;
    l.jenis = bacaInt("  Jenis (1=Magang, 2=Beasiswa) : ", 1, 2);
    do {
        bacaTeks("  Posisi / nama program        : ", l.nama, MAX_NAMA);
    } while (l.nama[0] == '\0');
    do {
        bacaTeks("  Perusahaan / penyelenggara   : ", l.instansi, MAX_NAMA);
    } while (l.instansi[0] == '\0');
    l.deadline = bacaTanggal();
    l.status = 0;
    bacaTeks("  Catatan (boleh kosong)       : ", l.catatan, MAX_CATATAN);

    data[jumlah++] = l;
    idBerikut++;
    simpanFile();
    printf("\nBerhasil ditambahkan dengan ID %d.\n", l.id);
}

static void tampilSemua(void) {
    printf("\n== Daftar Semua Lamaran ==\n");
    if (jumlah == 0) {
        printf("Belum ada data.\n");
        return;
    }
    headerTabel();
    for (int i = 0; i < jumlah; i++) barisTabel(&data[i]);
    garis('=', 100);
    printf("Total: %d lamaran\n", jumlah);
}

static void tampilRadar(void) {
    int ada = 0;
    printf("\n== RADAR DEADLINE (<= %d hari & belum selesai) ==\n", BATAS_RADAR);

    /* Urut sementara berdasarkan deadline lewat array indeks */
    int idx[MAX_DATA], n = 0;
    for (int i = 0; i < jumlah; i++) {
        int s = sisaHari(data[i].deadline);
        if (data[i].status < 3 && s <= BATAS_RADAR &&
            !(s < 0 && data[i].status > 0))
            idx[n++] = i;
    }
    for (int i = 1; i < n; i++) {
        int k = idx[i], j = i - 1;
        while (j >= 0 && kunciTanggal(data[idx[j]].deadline) >
                         kunciTanggal(data[k].deadline)) {
            idx[j + 1] = idx[j];
            j--;
        }
        idx[j + 1] = k;
    }
    if (n > 0) {
        headerTabel();
        for (int i = 0; i < n; i++) barisTabel(&data[idx[i]]);
        garis('=', 100);
        ada = 1;
    }
    if (!ada) printf("Aman! Tidak ada deadline mendesak saat ini.\n");
}

static void cariLamaran(void) {
    char kata[MAX_NAMA], a[MAX_NAMA], b[MAX_NAMA];
    int ketemu = 0;
    printf("\n== Cari Lamaran ==\n");
    bacaTeks("  Kata kunci (posisi/instansi) : ", kata, MAX_NAMA);
    if (kata[0] == '\0') return;

    for (int i = 0; i < jumlah; i++) {
        strcpy(a, data[i].nama);
        strcpy(b, data[i].instansi);
        if (strstr(a, kata) || strstr(b, kata)) {
            if (!ketemu) headerTabel();
            barisTabel(&data[i]);
            ketemu++;
        }
    }
    if (ketemu) garis('=', 100);
    printf(ketemu ? "Ditemukan %d data.\n" : "Tidak ada yang cocok.\n", ketemu);
}

static void ubahStatus(void) {
    printf("\n== Ubah Status ==\n");
    if (jumlah == 0) { printf("Belum ada data.\n"); return; }
    int id = bacaInt("  ID lamaran : ", 1, 1000000);
    int i = cariIndeksById(id);
    if (i < 0) { printf("ID tidak ditemukan.\n"); return; }
    printf("  %s - %s (status sekarang: %s)\n", data[i].nama,
           data[i].instansi, STATUS[data[i].status]);
    for (int s = 0; s < JUMLAH_STATUS; s++)
        printf("    %d. %s\n", s + 1, STATUS[s]);
    data[i].status = bacaInt("  Status baru (1-5) : ", 1, JUMLAH_STATUS) - 1;
    simpanFile();
    printf("Status diperbarui menjadi \"%s\".\n", STATUS[data[i].status]);
}

static void editLamaran(void) {
    char buf[MAX_CATATAN];
    printf("\n== Edit Lamaran ==\n");
    if (jumlah == 0) { printf("Belum ada data.\n"); return; }
    int id = bacaInt("  ID lamaran : ", 1, 1000000);
    int i = cariIndeksById(id);
    if (i < 0) { printf("ID tidak ditemukan.\n"); return; }
    printf("  (Kosongkan lalu Enter untuk mempertahankan nilai lama)\n");

    printf("  Posisi sekarang   : %s\n", data[i].nama);
    bacaTeks("  Posisi baru       : ", buf, MAX_NAMA);
    if (buf[0]) strcpy(data[i].nama, buf);

    printf("  Instansi sekarang : %s\n", data[i].instansi);
    bacaTeks("  Instansi baru     : ", buf, MAX_NAMA);
    if (buf[0]) strcpy(data[i].instansi, buf);

    printf("  Catatan sekarang  : %s\n", data[i].catatan);
    bacaTeks("  Catatan baru      : ", buf, MAX_CATATAN);
    if (buf[0]) strcpy(data[i].catatan, buf);

    if (bacaInt("  Ubah deadline? (1=Ya, 0=Tidak) : ", 0, 1))
        data[i].deadline = bacaTanggal();

    simpanFile();
    printf("Data diperbarui.\n");
}

static void hapusLamaran(void) {
    printf("\n== Hapus Lamaran ==\n");
    if (jumlah == 0) { printf("Belum ada data.\n"); return; }
    int id = bacaInt("  ID lamaran : ", 1, 1000000);
    int i = cariIndeksById(id);
    if (i < 0) { printf("ID tidak ditemukan.\n"); return; }
    printf("  Hapus \"%s - %s\"? ", data[i].nama, data[i].instansi);
    if (!bacaInt("(1=Ya, 0=Batal) : ", 0, 1)) {
        printf("Dibatalkan.\n");
        return;
    }
    for (int j = i; j < jumlah - 1; j++) data[j] = data[j + 1];
    jumlah--;
    simpanFile();
    printf("Data dihapus.\n");
}

static void urutkanData(void) {
    printf("\n== Urutkan Data ==\n");
    if (jumlah < 2) { printf("Data terlalu sedikit untuk diurutkan.\n"); return; }
    printf("  1. Deadline terdekat\n  2. Nama instansi (A-Z)\n");
    int p = bacaInt("  Pilih (1-2) : ", 1, 2);

    for (int i = 0; i < jumlah - 1; i++) {
        for (int j = 0; j < jumlah - 1 - i; j++) {
            int tukar;
            if (p == 1)
                tukar = kunciTanggal(data[j].deadline) >
                        kunciTanggal(data[j + 1].deadline);
            else
                tukar = strcmp(data[j].instansi, data[j + 1].instansi) > 0;
            if (tukar) {
                Lamaran tmp = data[j];
                data[j] = data[j + 1];
                data[j + 1] = tmp;
            }
        }
    }
    simpanFile();
    printf("Data berhasil diurutkan.\n");
    tampilSemua();
}

static void tampilStatistik(void) {
    int perStatus[JUMLAH_STATUS] = {0};
    int magang = 0, beasiswa = 0, terlewat = 0, mendesak = 0;

    printf("\n== Statistik ==\n");
    if (jumlah == 0) { printf("Belum ada data.\n"); return; }

    for (int i = 0; i < jumlah; i++) {
        perStatus[data[i].status]++;
        if (data[i].jenis == 1) magang++; else beasiswa++;
        int s = sisaHari(data[i].deadline);
        if (data[i].status == 0 && s < 0) terlewat++;
        if (data[i].status < 3 && s >= 0 && s <= 7) mendesak++;
    }
    printf("  Total lamaran      : %d (Magang: %d, Beasiswa: %d)\n",
           jumlah, magang, beasiswa);
    for (int s = 0; s < JUMLAH_STATUS; s++)
        printf("  %-18s : %d\n", STATUS[s], perStatus[s]);
    printf("  Deadline <= 7 hari : %d\n", mendesak);
    printf("  Terlewat (belum daftar) : %d\n", terlewat);

    int selesai = perStatus[3] + perStatus[4];
    if (selesai > 0)
        printf("  Tingkat diterima   : %.1f%% dari %d hasil akhir\n",
               perStatus[3] * 100.0 / selesai, selesai);
}

/* ---------- Menu utama ---------- */

static void tampilMenu(void) {
    printf("\n");
    garis('=', 52);
    printf("   DEADLINERADAR - Pelacak Magang & Beasiswa\n");
    garis('=', 52);
    printf("  1. Tambah lamaran\n");
    printf("  2. Lihat semua lamaran\n");
    printf("  3. Radar deadline terdekat\n");
    printf("  4. Cari lamaran\n");
    printf("  5. Ubah status lamaran\n");
    printf("  6. Edit lamaran\n");
    printf("  7. Hapus lamaran\n");
    printf("  8. Urutkan data\n");
    printf("  9. Statistik\n");
    printf("  0. Keluar\n");
    garis('-', 52);
}

int main(void) {
    muatFile();

    printf("\nSelamat datang di DeadlineRadar!\n");
    if (jumlah > 0) tampilRadar();

    int pilihan;
    do {
        tampilMenu();
        pilihan = bacaInt("Pilih menu (0-9) : ", 0, 9);
        switch (pilihan) {
            case 1: tambahLamaran();  break;
            case 2: tampilSemua();    break;
            case 3: tampilRadar();    break;
            case 4: cariLamaran();    break;
            case 5: ubahStatus();     break;
            case 6: editLamaran();    break;
            case 7: hapusLamaran();   break;
            case 8: urutkanData();    break;
            case 9: tampilStatistik();break;
            case 0: simpanFile();
                    printf("\nData tersimpan. Semoga semua lamaranmu lolos!\n");
                    break;
        }
        if (pilihan != 0) tekanEnter();
    } while (pilihan != 0);

    return 0;
}

## Kendala

Pada versi non-final DeadlineRadar, fitur pencarian lamaran masih membedakan huruf besar dan huruf kecil. Misalnya, data instansi tersimpan sebagai "Telkom", tetapi ketika pengguna mencari dengan kata kunci "telkom", program menampilkan pesan "Tidak ada yang cocok". Hal ini terjadi karena fungsi `strstr` membandingkan karakter apa adanya, sehingga huruf "T" dan "t" dianggap berbeda. Akibatnya, pengguna bisa mengira datanya belum tersimpan.

## Upaya Perbaikan

Upaya perbaikan dilakukan pada fungsi `cariLamaran()` dengan mengubah kata kunci, nama posisi, dan nama instansi menjadi huruf kecil menggunakan fungsi `tolower` sebelum dibandingkan dengan `strstr`. Pengubahan pada posisi dan instansi dilakukan pada salinannya (variabel `a` dan `b`), sehingga penulisan data asli tetap tidak berubah. Program kemudian dikompilasi dan diuji ulang. Hasilnya, pencarian dengan kata kunci "telkom", "Telkom", maupun "TELKOM" menampilkan data yang sama.