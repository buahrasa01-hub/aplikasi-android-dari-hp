# Panduan: Bikin Aplikasi Android dari HP

Panduan ini menemani video tutorial channel **Bu Ah** (@buah2891). Kalian
membangun tiga aplikasi dengan MIT App Inventor, langsung dari browser HP —
tanpa laptop, tanpa ketik kode.

> **Jujur dulu:** panduan ini berupa **langkah tertulis** — daftar komponen,
> properti, dan blok yang dijelaskan dengan kata-kata. Tidak ada tangkapan
> layar Blocks di sini. Kalau kalian sudah meng-import file `.aia` dari repo
> ini, kalian bisa membandingkan langkah-langkah di bawah dengan isi proyek
> yang sudah jadi itu.

## Persiapan (sekali saja, untuk ketiga proyek)

1. Buka [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu/) di browser
   HP kalian, lalu masuk dengan akun Google.
2. Klik **Start new project**, beri nama proyek (misalnya `HaloApp`), lalu klik
   **OK**.
3. Kalian akan melihat dua tampilan utama:
   - **Designer** — tempat menyusun tampilan aplikasi (tombol, label, kotak teks).
     Komponen diambil dari palet di kiri, diletakkan di layar HP di tengah, dan
     propertinya diatur di panel **Properties** di kanan.
   - **Blocks** — tempat menyusun logika aplikasi dengan menyeret blok.
     Pindah ke sini lewat tombol **Blocks** di kanan atas.
4. Untuk menguji di HP: instal aplikasi **MIT AI2 Companion** dari Play Store,
   lalu di App Inventor klik **Connect → AI Companion** dan pindai kode QR yang
   muncul.

---

## Proyek 1 — HaloApp: aplikasi pertama

**Hasil akhir:** layar berisi satu label dan satu tombol. Ketuk tombol, label
berubah menjadi "Halo, dunia!"

### Designer — komponen dan propertinya

| Komponen | Nama | Properti yang diatur |
|---|---|---|
| Label | `LabelSapa` | Teks: `Ketuk tombol di bawah ini.` — Ukuran huruf: 18 — Lebar: Fill parent |
| Button | `TombolHalo` | Teks: `Sapa Aku` — Ukuran huruf: 16 — Lebar: Fill parent |

Cara menambahkannya: dari palet **User Interface**, seret **Label** ke layar,
lalu seret **Button** ke bawah label. Klik tiap komponen sekali, lalu ubah
propertinya di panel **Properties**.

### Blocks — logikanya

Satu rangkaian blok saja:

1. Ambil blok **ketika TombolHalo.Diklik** (dari laci `TombolHalo`, kelompok
   event). Blok ini berjalan setiap kali tombol diketuk.
2. Di dalam blok itu, letakkan blok **set LabelSapa.Teks ke** (dari laci
   `LabelSapa`, kelompok setter).
3. Sambungkan ke soket nilai blok itu sebuah blok **teks** (dari laci `Text`)
   berisi `Halo, dunia!`.

Dibaca sebagai kalimat: *"Ketika TombolHalo diklik, atur teks LabelSapa
menjadi 'Halo, dunia!'."*

### Uji

Klik **Connect → AI Companion**, pindai QR, ketuk tombol di HP — label berubah.

---

## Proyek 2 — Kalkulator: tambah, kurang, kali, bagi

**Hasil akhir:** dua kotak angka, empat tombol operasi (+ − × ÷), dan label
hasil. Bagi dengan nol menampilkan pesan `Tidak bisa dibagi dengan nol`,
bukan crash.

### Designer — komponen dan propertinya

| Komponen | Nama | Properti yang diatur |
|---|---|---|
| Label | `LabelJudul` | Teks: `Kalkulator` — Ukuran huruf: 24 — Tebal: dicentang — Lebar: Fill parent |
| TextBox | `Angka1` | Hint (petunjuk): `Angka pertama` — NumbersOnly (hanya angka): dicentang — Lebar: Fill parent |
| TextBox | `Angka2` | Hint: `Angka kedua` — NumbersOnly: dicentang — Lebar: Fill parent |
| HorizontalArrangement | `BarisOperasi` | Lebar: Fill parent |
| Button (di dalam BarisOperasi) | `TombolTambah` | Teks: `+` — Lebar: Fill parent |
| Button (di dalam BarisOperasi) | `TombolKurang` | Teks: `-` — Lebar: Fill parent |
| Button (di dalam BarisOperasi) | `TombolKali` | Teks: `×` — Lebar: Fill parent |
| Button (di dalam BarisOperasi) | `TombolBagi` | Teks: `÷` — Lebar: Fill parent |
| Label | `LabelHasil` | Teks: `Hasil akan muncul di sini.` — Ukuran huruf: 18 — Lebar: Fill parent |

Keempat tombol diletakkan **di dalam** `BarisOperasi` (seret tombol ke atas
kotak HorizontalArrangement sampai kotaknya terpilih), supaya keempatnya
berjejer dalam satu baris.

### Blocks — logikanya

**Tombol tambah** — rangkaian:

1. Blok **ketika TombolTambah.Diklik**.
2. Di dalamnya: blok **set LabelHasil.Teks ke**.
3. Sambungkan ke soket nilai blok itu blok **tambah** (dari laci `Math`,
   blok `+` dengan dua soket angka).
4. Soket pertama blok tambah: blok **Angka1.Teks** (dari laci `Angka1`,
   kelompok getter). Soket kedua: blok **Angka2.Teks**.

Dibaca: *"Ketika TombolTambah diklik, atur teks LabelHasil menjadi
Angka1.Teks ditambah Angka2.Teks."*

**Tombol kurang** — sama persis, ganti blok `+` dengan blok **kurang**
(`-`, dari laci `Math`).

**Tombol kali** — sama persis, ganti dengan blok **kali** (`×`, dari laci
`Math`).

**Tombol bagi** — pakai blok **jika-maka-sebaliknya** (dari laci `Control`),
karena ada yang harus dicek dulu:

1. Blok **ketika TombolBagi.Diklik**.
2. Di dalamnya: blok **jika … maka … sebaliknya …**.
3. Soket kondisi blok jika: blok **sama dengan** (`=`, dari laci `Logic`).
   Sisi kiri: blok **Angka2.Teks**. Sisi kanan: blok **angka** `0` (dari
   laci `Math`).
4. Di bagian **maka** (kondisi benar, artinya Angka2 = 0): blok
   **set LabelHasil.Teks ke** blok teks `Tidak bisa dibagi dengan nol`.
5. Di bagian **sebaliknya**: blok **set LabelHasil.Teks ke** blok **bagi**
   (`÷`, dari laci `Math`) dengan soket pertama **Angka1.Teks** dan soket
   kedua **Angka2.Teks**.

Dibaca: *"Ketika TombolBagi diklik: jika Angka2 sama dengan 0, tampilkan
'Tidak bisa dibagi dengan nol'; kalau tidak, tampilkan Angka1 dibagi Angka2."*

### Uji

Masukkan 10 dan 5, ketuk `+` → 15. Ketuk `÷` → 2. Kosongkan Angka2 jadi 0,
ketuk `÷` → muncul pesan, aplikasi tidak crash.

---

## Proyek 3 — DaftarTugas: daftar yang bisa ditambah dan dihapus

**Hasil akhir:** kotak teks untuk menulis tugas, tombol Tambah, dan daftar
tugas. Tugas baru masuk ke daftar. Ketuk sebuah tugas di daftar, tugas itu
terhapus.

### Designer — komponen dan propertinya

| Komponen | Nama | Properti yang diatur |
|---|---|---|
| Label | `LabelJudul` | Teks: `Daftar Tugas` — Ukuran huruf: 24 — Tebal: dicentang — Lebar: Fill parent |
| TextBox | `KotakTugas` | Hint: `Tulis tugas baru...` — Lebar: Fill parent |
| Button | `TombolTambah` | Teks: `Tambah` — Ukuran huruf: 16 — Lebar: Fill parent |
| ListView | `DaftarList` | Lebar: Fill parent — Tinggi: 300 piksel |
| Label | `LabelInfo` | Teks: `Ketuk sebuah tugas untuk menghapusnya.` — Lebar: Fill parent |

### Blocks — logikanya

**Variabel global dulu** (dari laci `Variables`):

1. Buat blok **inisialisasi variabel global** bernama `daftarTugas`.
2. Sambungkan ke soket nilainya blok **buat daftar kosong** (dari laci
   `Lists`, blok `create empty list`).

Dibaca: *"Buat variabel global bernama daftarTugas, isinya daftar kosong."*
Daftar inilah yang disimpan di memori; `DaftarList` di layar hanya
menampilkannya.

**Tombol Tambah** — rangkaian:

1. Blok **ketika TombolTambah.Diklik**.
2. Di dalamnya: blok **jika … maka … sebaliknya …**.
3. Soket kondisi: blok **tidak sama dengan** (`≠`, dari laci `Logic`).
   Sisi kiri: blok **KotakTugas.Teks**. Sisi kanan: blok **teks kosong**
   (blok teks yang isinya dibiarkan kosong).
4. Di bagian **maka** (kotak teks tidak kosong), empat blok berurutan:
   - Blok **tambahkan item ke daftar** (dari laci `Lists`): daftarnya
     blok **ambil variabel global daftarTugas**, itemnya blok
     **KotakTugas.Teks**.
   - Blok **set DaftarList.Elements ke** blok **ambil variabel global
     daftarTugas** — ini yang membuat daftar di layar ikut berubah.
   - Blok **set KotakTugas.Teks ke** blok teks kosong — supaya kotak teks
     bersih lagi setelah tugas ditambahkan.
   - Blok **set LabelInfo.Teks ke** blok teks `Tugas ditambahkan.`
5. Di bagian **sebaliknya** (kotak teks kosong): blok
   **set LabelInfo.Teks ke** blok teks `Tulis dulu tugasnya di kotak teks.`

Dibaca: *"Ketika TombolTambah diklik: jika KotakTugas tidak kosong,
tambahkan isinya ke daftarTugas, tampilkan daftarTugas di DaftarList,
kosongkan KotakTugas, dan beri tahu 'Tugas ditambahkan.' Kalau kosong,
beri tahu 'Tulis dulu tugasnya di kotak teks.'"*

**Menghapus tugas** — rangkaian:

1. Blok **ketika DaftarList.SetelahDipilih** (`AfterPicking`, dari laci
   `DaftarList`).
2. Di dalamnya, tiga blok berurutan:
   - Blok **hapus item dari daftar** (dari laci `Lists`): daftarnya blok
     **ambil variabel global daftarTugas**, indeksnya blok
     **DaftarList.SelectionIndex** (nomor urut tugas yang diketuk).
   - Blok **set DaftarList.Elements ke** blok **ambil variabel global
     daftarTugas** — supaya daftar di layar ikut berubah.
   - Blok **set LabelInfo.Teks ke** blok teks `Tugas dihapus.`

Dibaca: *"Ketika sebuah tugas di DaftarList diketuk, hapus tugas di nomor
urut itu dari daftarTugas, tampilkan lagi daftarTugas di DaftarList, dan
beri tahu 'Tugas dihapus.'"*

### Uji

Tulis `Beli susu`, ketuk Tambah → muncul di daftar. Tulis `Cuci motor`,
ketuk Tambah → muncul juga. Ketuk `Beli susu` di daftar → hilang dari
daftar. Ketuk Tambah saat kotak kosong → muncul pesan
`Tulis dulu tugasnya di kotak teks.`

---

## Membangun APK (opsional)

Kalau aplikasi sudah jalan di AI Companion dan kalian mau file APK untuk
dipasang tanpa App Inventor:

1. Di App Inventor, klik **Build → App (provide QR code for .apk)**.
2. Tunggu sampai kode QR muncul, lalu pindai dengan HP kalian untuk mengunduh
   APK-nya.

Selamat mencoba — dan kalau ada langkah yang tidak jalan seperti di panduan
ini, beri tahu lewat Issue di repo ini.
