# Aescrypt

Aescrypt is a small website that encrypts and decrypts text with a password, using AES in the browser. It was made in 2023 as the final assignment for an Information Security course in Informatics at Universitas Siliwangi.

![Preview of Aescrypt](https://github.com/syauqi/restawrant/assets/46257169/96204055-dbf7-4e19-ac1d-4a2d2ce8f449)

Live demo: https://aescrypt.netlify.app/

> **Do not use this for real secrets.** It is coursework. The encryption is set up in a weak way, as explained under "Known limits".

## Status

This repo was archived in December 2026 and is read-only. The code was last changed in 2023. You can still clone or fork it, but it gets no fixes or updates.

## What it does

- Encrypts a text with a password and shows the result in a popup
- Decrypts that result again with the same password
- Copies the result to the clipboard with one button

The encryption runs in your browser. The code does not send your text or password to a server. The site text is in Indonesian.

| File | Purpose |
| --- | --- |
| `index.html` | Start page with links to the two tools |
| `encrypt.html` | Turns text into ciphertext |
| `decrypt.html` | Turns ciphertext back into text |

## Built with

- HTML and plain JavaScript
- crypto-js 4.0.0
- Tailwind CSS through the Play CDN, with no fixed version
- Inter font

The libraries and the font load from other servers, so you need an internet connection.

## Run it locally

You need Git, a web browser and a small local web server. The buttons on the start page use links that begin with `/`, so they do not work when you open `index.html` with a double-click.

```bash
git clone https://github.com/syauqi/aescrypt.git
cd aescrypt
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser. On Windows the command may be `python` in place of `python3`. Start the server inside the `aescrypt` folder, or the links will point to the wrong place.

Only the start page needs the server. You can also open `encrypt.html` or `decrypt.html` directly with a double-click.

If you do not have Python, any other static server is fine, for example the Live Server extension in Visual Studio Code.

## Known limits

Security:

- It uses AES in ECB mode. In this mode, equal blocks of text in a message give equal encrypted blocks, so patterns can show.
- The key is made from the password with an old and fast method. This gives short or common passwords little protection.
- Nothing checks if a message was changed after it was encrypted.
- The password is visible while you type, and the page accepts an empty password.
- The crypto-js project has been discontinued by its authors.

For real use, look at the Web Crypto API that is built into browsers, with AES-GCM and a slow key method such as PBKDF2.

Other:

- A wrong password usually gives an empty result, or nothing happens. There is no error message.
- The Tailwind Play CDN is meant for trying things out, not for live websites.
- The "Lihat Artikel Ilmiah" link on the start page does not lead anywhere.

## Credits

- [crypto-js](https://github.com/brix/crypto-js) for the AES code
- [Tailwind CSS](https://tailwindcss.com/) for the styling
- [Heroicons](https://heroicons.com/) for the arrow icon
- [Inter](https://rsms.me/inter/) for the font

## Support

If this project helped you, you can support the author on Trakteer.

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Support on Trakteer"></a>

## License

Copyright (c) 2023 Syauqizaidan Khairan Khalaf.

The code written for this project is under the [MIT licence](LICENSE). The libraries, the icon and the font keep their own licences.

## Ringkasan (Bahasa Indonesia)

Aescrypt adalah website kecil untuk mengenkripsi dan mendekripsi teks dengan password, memakai algoritma AES di browser. Website ini dibuat pada 2023 sebagai tugas akhir mata kuliah Keamanan Informasi, Informatika, Universitas Siliwangi.

**Status:** repo ini diarsipkan pada Desember 2026 dan hanya bisa dibaca. Kamu masih bisa clone atau fork, tetapi tidak ada perbaikan atau pembaruan lagi.

**Penting:** jangan pakai untuk data yang benar-benar rahasia. Ini tugas kuliah, dan cara enkripsinya lemah (mode ECB dan pembuatan kunci cara lama).

**Cara menjalankan:**

1. Clone repo ini, lalu masuk ke folder `aescrypt`.
2. Jalankan `python3 -m http.server 8000`. Di Windows perintahnya bisa `python -m http.server 8000`.
3. Buka http://localhost:8000 di browser.

Jangan hanya klik dua kali `index.html`, karena tombol di halaman awal tidak akan berfungsi. Kalau tidak mau memakai server, buka langsung `encrypt.html` atau `decrypt.html`. Kamu juga bisa memakai ekstensi Live Server di Visual Studio Code. Koneksi internet tetap diperlukan.
