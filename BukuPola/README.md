# Jahit Sendiri

Halaman jualan satu muka (HTML sahaja, tiada build).

## Tukar tetapan
Buka `index.html`, cari blok `CONFIG` dalam `<script>`:
- `wa`: nombor WhatsApp, format `60123456789`
- `produk`: nama buku
- `pakej`: nama dan harga setiap pakej
- `pos`: kos pos Semenanjung (`sm`) dan Sabah/Sarawak (`ss`)
- `payLink`: pautan bayaran online (pilihan)

## Deploy ke Cloudflare Pages
1. Upload folder ini ke repo GitHub.
2. Cloudflare Dashboard > Workers & Pages > Create > Pages > Connect to Git.
3. Pilih repo. Framework preset: None. Build command: kosong. Build output directory: `/`.
4. Save and Deploy. Tambah domain sendiri di tab Custom domains.

## Pixel iklan
Letak kod Meta Pixel atau TikTok Pixel dalam `<head>` di `index.html`.
