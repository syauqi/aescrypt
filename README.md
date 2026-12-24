# Aescrypt

Aescrypt adalah website kecil untuk enkripsi dan dekripsi pesan teks dengan password, memakai algoritma AES langsung di browser. Project ini dibuat pada 2023 sebagai tugas akhir mata kuliah Keamanan Informasi, Informatika, Universitas Siliwangi.

![Tampilan Aescrypt](https://github.com/syauqi/restawrant/assets/46257169/96204055-dbf7-4e19-ac1d-4a2d2ce8f449)

Halaman demo: https://aescrypt.netlify.app/

> **Jangan pakai ini untuk data yang benar-benar rahasia.** Ini tugas kuliah. Pengaturan enkripsinya lemah, penjelasannya ada di bagian "Keterbatasan".

## Status

Repo ini diarsipkan pada Desember 2026 dan hanya bisa dibaca (read-only). Kodenya terakhir diubah pada 2023. Kamu masih bisa clone atau fork, tapi tidak ada perbaikan atau pembaruan lagi.

## Fitur

- Enkripsi pesan teks dengan password, hasilnya muncul di popup
- Dekripsi hasil tersebut dengan password yang sama
- Salin hasilnya ke clipboard dengan satu tombol

Proses enkripsinya berjalan di browser kamu. Kodenya tidak mengirim teks atau password kamu ke server. Teks di website ini memakai bahasa Indonesia.

| File | Fungsi |
| --- | --- |
| `index.html` | Halaman awal dengan link ke kedua fitur |
| `encrypt.html` | Mengubah teks menjadi ciphertext |
| `decrypt.html` | Mengubah ciphertext kembali menjadi teks |

## Dibuat dengan

- HTML dan Vanilla JavaScript
- crypto-js 4.0.0
- Tailwind CSS lewat Play CDN, tanpa versi yang dikunci
- Font Inter

Library dan font-nya dimuat dari server lain, jadi kamu butuh koneksi internet.

## Cara menjalankan di komputer kamu

Yang perlu disiapkan: Git, web browser, dan web server lokal yang sederhana. Tombol di halaman awal memakai link yang diawali `/`, jadi tidak berfungsi kalau `index.html` dibuka dengan klik dua kali.

```bash
git clone https://github.com/syauqi/aescrypt.git
cd aescrypt
python3 -m http.server 8000
```

Setelah itu buka http://localhost:8000 di browser. Di Windows, perintahnya bisa jadi `python`, bukan `python3`. Jalankan server dari dalam folder `aescrypt`, kalau tidak, link-nya akan mengarah ke tempat yang salah.

Yang butuh server hanya halaman awal. Kamu juga bisa langsung membuka `encrypt.html` atau `decrypt.html` dengan klik dua kali.

Kalau tidak punya Python, kamu bisa pakai static server lain, misalnya ekstensi Live Server di Visual Studio Code.

## Keterbatasan

Keamanan:

- Aescrypt memakai AES dengan mode ECB. Di mode ini, blok teks yang sama dalam satu pesan menghasilkan blok terenkripsi yang sama, jadi polanya bisa terlihat.
- Kuncinya dibuat dari password dengan metode lama yang cepat. Akibatnya, password yang pendek atau umum kurang terlindungi.
- Tidak ada pengecekan apakah pesan diubah setelah dienkripsi.
- Password terlihat saat kamu mengetik, dan halamannya menerima password kosong.
- Project crypto-js sudah dihentikan oleh pembuatnya.

Untuk kebutuhan sungguhan, pelajari Web Crypto API yang sudah ada di browser, dengan AES-GCM dan metode pembuatan kunci yang lambat seperti PBKDF2.

Lainnya:

- Kalau password salah, biasanya hasilnya kosong atau tidak terjadi apa-apa. Tidak ada pesan error.
- Tailwind Play CDN ditujukan untuk coba-coba, bukan untuk website yang sudah live.
- Link "Lihat Artikel Ilmiah" di halaman awal tidak mengarah ke mana pun.

## Kredit

- [crypto-js](https://github.com/brix/crypto-js) untuk kode AES
- [Tailwind CSS](https://tailwindcss.com/) untuk tampilan
- [Heroicons](https://heroicons.com/) untuk ikon panah
- [Inter](https://rsms.me/inter/) untuk font

## Dukungan

Kalau project ini membantu kamu, kamu bisa mendukung saya di Trakteer.

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Trakteer Saya"></a>

## Lisensi

Copyright (c) 2023 Syauqizaidan Khairan Khalaf.

Kode yang ditulis untuk project ini memakai [lisensi MIT](LICENSE). Library, ikon, dan font tetap mengikuti lisensi masing-masing.
