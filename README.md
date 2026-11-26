# Bikin Aplikasi Android dari HP

Proyek contoh untuk tutorial YouTube channel **Bu Ah** (@buah2891): bikin aplikasi
Android dari HP, tanpa laptop, tanpa ketik kode, gratis — pakai
[MIT App Inventor](https://ai2.appinventor.mit.edu/).

🎥 **Video tutorial:** https://youtu.be/

> Tautan video di atas masih placeholder — URL final video tutorial akan diisi di sini.

## Isi repo ini

| Proyek | File | Isinya |
|---|---|---|
| **HaloApp** | `HaloApp/HaloApp.aia` | Aplikasi pertama: 1 tombol + 1 label. Ketuk tombol, label berubah jadi "Halo, dunia!" |
| **Kalkulator** | `Kalkulator/Kalkulator.aia` | 2 kotak angka + 4 tombol operasi (+ − × ÷) + label hasil. Bagi dengan nol menampilkan pesan, bukan crash. |
| **DaftarTugas** | `DaftarTugas/DaftarTugas.aia` | Kotak teks + tombol Tambah + daftar. Tugas baru masuk daftar; ketuk sebuah tugas untuk menghapusnya. |

Panduan langkah-demi-langkah membangun ketiga proyek ini dari nol ada di
[`PANDUAN.md`](PANDUAN.md) — berupa langkah tertulis, tanpa tangkapan layar.

## Cara import file .aia

1. Buka [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu/) di browser HP
   kalian, lalu masuk dengan akun Google.
2. Klik menu **Projects** → **Import project (.aia) from my computer**.
3. Pilih file `.aia` dari repo ini, lalu klik **OK**.
4. Proyek langsung terbuka di App Inventor — kalian bisa melihat tampilannya di
   **Designer** dan logikanya di **Blocks**.
5. Untuk memasang ke HP: hubungkan HP lewat **Connect → AI Companion**, atau
   bangun file APK lewat **Build → App (provide QR code for .apk)**.

## Tentang file .aia di repo ini — dibaca dulu, biar jujur

File `.aia` di repo ini **dibangun manual** mengikuti format proyek MIT App
Inventor yang sebenarnya (ZIP berisi `project.properties`,
`src/appinventor/ai_buahrasa01/<NamaProyek>/Screen1.scm` dan `Screen1.bky`),
dengan mengacu pada dokumentasi dan contoh format App Inventor. Formatnya
mengikuti perkakas open-source App-Inventor-Studio yang sudah terbukti
menghasilkan file `.aia` yang bisa diimpor.

Yang **sudah diverifikasi** di sini (26 November 2026, sebelum repo ini
diterbitkan):

- Setiap `.aia` adalah ZIP yang utuh dan berisi tepat 3 file, tanpa file ekstra.
- `project.properties` konsisten dengan nama proyek dan jalur file di dalam ZIP.
- `Screen1.scm` bisa diurai sebagai JSON dan memuat semua komponen yang dipakai.
- `Screen1.bky` bisa diurai sebagai XML, semua id blok unik, semua tipe blok
  dikenal, dan setiap blok yang merujuk komponen cocok dengan komponen di
  `Screen1.scm`.

Yang **belum diverifikasi**:

- File-file ini **belum dibuka di aplikasi web App Inventor** (ai2.appinventor.mit.edu)
  dan **belum dibangun menjadi APK**. Kalau kalian menemukan masalah saat
  import — misalnya sebuah blok tidak muncul seperti yang dijelaskan di
  `PANDUAN.md` — silakan buka Issue di repo ini dan sertakan pesan error yang
  muncul.

Catatan soal format: file `.aia` modern dari App Inventor **tidak** berisi file
`.yail` — file `.yail` dibuat oleh server build App Inventor dari blok-blok
kalian saat APK dibangun. Jadi di dalam `.aia` ini memang hanya ada
`project.properties`, `Screen1.scm`, dan `Screen1.bky`.

## Repo lain dari channel ini

- [drama-ai-pipeline](https://github.com/buahrasa01-hub/drama-ai-pipeline)
- [cloud9-booth-game](https://github.com/buahrasa01-hub/cloud9-booth-game)
- [coding-dari-nol-hp](https://github.com/buahrasa01-hub/coding-dari-nol-hp)

## Lisensi

Proyek ini berlisensi MIT — lihat file [`LICENSE`](LICENSE). Kalian bebas
memakai, mengubah, dan membagikan proyek contoh ini, termasuk untuk keperluan
komersial, selama menyertakan pemberitahuan lisensi MIT.

## Dukung channel ini

Kalau repo ini membantu kalian, beri bintang ⭐ di pojok kanan atas halaman ini
— gratis, dan membantu channel ini menjangkau lebih banyak orang. Jangan lupa
tonton juga video tutorialnya di channel **Bu Ah** (@buah2891).
