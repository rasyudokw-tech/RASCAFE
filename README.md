# RASCAFE V3

Website demo cafe fiktif untuk portofolio **RASWEB**. Bukan cafe asli; tidak ada pemesanan atau checkout.

## Cara menjalankan
Buka `index.html` di browser (perlu internet untuk foto Unsplash dan Google Fonts), atau jalankan server statis:

    python3 -m http.server 8000   # lalu buka http://localhost:8000

Tanpa langkah build; dapat langsung di-deploy ke hosting statis (mis. GitHub Pages).

## Struktur
    index.html
    css/cafe.css       gaya (palet #6F4E37 / #C69C6D / #3B2720)
    js/cafe.js         interaksi (reveal, hamburger, menu filter, lightbox, FAQ, form)
    assets/logo.svg, icon.svg
    CREDITS.md         sumber & lisensi foto
    CHANGELOG-V2-V3.md laporan perubahan

## Menambah / mengubah menu
Setiap menu adalah `<article class="menu-card" data-cat="..." data-name="...">` di dalam `.menu-group` kategorinya. Kategori: coffee, noncoffee, main, light, dessert. Filter dan pencarian otomatis mengenali kartu baru; perbarui angka pada tombol kategori.

## Catatan
- Foto dimuat dari `images.unsplash.com` (Unsplash License). ID foto dapat diganti di `index.html`.
- Form kontak membuka WhatsApp +62 857-5954-7987 dengan pesan konsultasi pembuatan website.
