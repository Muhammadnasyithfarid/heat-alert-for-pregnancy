# Video Interaktif Heat Alert for Pregnancy

Website statis berupa panduan interaktif penggunaan website **Heat Alert for Pregnancy** melalui simulasi layar ponsel. Materi mencakup halaman depan, pendaftaran/login, menu pengguna ibu hamil, panel admin/bidan, serta kuis singkat.

## Menjalankan secara lokal

1. Unduh atau clone repository ini.
2. Buka folder repository.
3. Jalankan `index.html` menggunakan browser (Chrome, Firefox, atau Edge).

Tidak memerlukan instalasi dependency atau server backend untuk menjalankan panduan interaktif ini.

## Publikasi menggunakan GitHub Pages

1. Buat repository baru di GitHub, misalnya `heat-alert-for-pregnancy`.
2. Atur visibilitas repository menjadi **Public**.
3. Upload seluruh isi folder ini ke root repository. Pastikan `index.html` berada langsung di root, bukan di dalam folder tambahan.
4. Buka **Settings → Pages**.
5. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
7. Tunggu proses deployment selesai. GitHub akan menampilkan URL website pada halaman Pages, biasanya:
   `https://USERNAME.github.io/heat-alert-for-pregnancy/`

## Struktur

- `index.html` — halaman utama dan seluruh logika interaktif.
- `img/` — gambar/screenshot pendukung panduan.
- `fonts/` — font lokal beserta file lisensinya.

## Catatan

- Pertahankan struktur folder `img/` dan `fonts/`; file HTML memuat aset dari folder tersebut.
- Website ini bersifat statis. Fitur yang membutuhkan backend atau layanan eksternal pada website utama tidak otomatis dijalankan oleh panduan ini.
- Sebelum dipublikasikan secara publik, pastikan gambar/screenshot tidak menampilkan data pribadi, email, nomor telepon, token, password, alamat, atau informasi internal.
- Pastikan Anda memiliki hak untuk memublikasikan seluruh gambar, font, teks, dan materi yang disertakan.
- Font menyertakan file lisensi masing-masing di folder `fonts/`.
