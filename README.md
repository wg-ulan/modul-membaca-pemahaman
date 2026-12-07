# E-Modul Siaga Bencana

Membaca Penjelasan, Memahami Sebab-Akibat, Memilih Tindakan
Wulan Gustiani (2300956), PBSI FPBS Universitas Pendidikan Indonesia, 2026

E-modul ini di-hosting di GitHub Pages. Jawaban siswa disimpan ke Google Sheet melalui Google Apps Script,
dan mode guru (menu Data Jawaban Siswa) membaca data dari Google Sheet yang sama.

## Isi
- `index.html`: tampilan dan logika e-modul
- `data.json`: isi materi ketiga unit
- `img/`: gambar e-modul

## Menghubungkan ke basis data
1. Pasang proyek Apps Script (folder 1-Apps-Script) dan deploy sebagai aplikasi web.
2. Buka `index.html` dengan Notepad, cari `API_URL`, lalu tempel alamat aplikasi web yang berakhiran `/exec`:
   `const API_URL='https://script.google.com/macros/s/..../exec';`
3. Simpan, lalu unggah ulang `index.html` ke repositori.

## GitHub Pages
Settings > Pages > Source: Deploy from a branch > Branch: `main`, folder `/ (root)` > Save.
Alamat e-modul: `https://<nama-pengguna>.github.io/<nama-repositori>/`
