# Komodo Season Trip – Web Publik (11 bahasa)

Halaman per bahasa (11 bahasa, semua di folder yang sama, tanpa subfolder):
index.html (Indonesia), en.html, zh.html, ms.html, ru.html, es.html, pt.html, it.html, de.html, fr.html, ar.html (RTL)

Berkas lain:
- kapal.json : data paket, harga, nomor WhatsApp, dan terjemahan paket. Diperbarui lewat admin.
- hero.webp, bg.webp : foto latar.
- pukaya-*.webp, halfday-*.webp, citytour-*.webp, charter-*.webp : foto galeri paket.
- robots.txt : mengizinkan mesin pencari dan menunjuk ke sitemap.
- sitemap.xml : daftar URL publik untuk mesin pencari.

Catatan SEO:
0. Harga di JSON-LD harus sama dengan harga yang tampil di halaman (One Day Rp1.200.000, Half Day Rp600.000, City Tour Rp700.000). Jangan menulis availability InStock kecuali ketersediaan sudah dikonfirmasi.
1. Daftarkan situs di Google Search Console, lalu kirim sitemap:
   https://darwin9415.github.io/Komodo-season-trip/sitemap.xml
2. Tag canonical dan hreflang dibuat otomatis oleh skrip sesuai alamat situs.
3. Paket baru yang ditambah lewat admin tampil dalam bahasa Indonesia di halaman bahasa lain sampai terjemahannya ditambahkan.
