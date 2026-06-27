# SAB Tour & Travel

Landing page satu halaman untuk **SAB Tour & Travel**, layanan transportasi wisata premium di Malang, Jawa Timur. Dibuat dengan HTML, CSS, dan JavaScript murni (tanpa framework, tanpa build step).

Tagline: *Perjalanan Nyaman, Kenangan Tak Terlupakan.*

## Fitur

- Single page responsif (mobile-first), siap deploy tanpa build.
- Section: hero, statistik, paket wisata, armada, layanan korporat, form penawaran, testimoni (widget Google Reviews via Trustindex), crew, galeri, tentang kami, kontak.
- Form penawaran korporat yang mengirim pesan otomatis ke WhatsApp.
- Animasi ringan (fade-in saat scroll, count-up statistik) dengan dukungan `prefers-reduced-motion`.
- Floating WhatsApp button.
- SEO dasar: Open Graph tags + schema LocalBusiness/TravelAgency.
- Kerangka conversion tracking untuk Google Ads.
- Halaman kebijakan privasi.

## Struktur Proyek

```
.
├── index.html        # Halaman utama (HTML + CSS + JS dalam satu file)
├── privacy.html      # Halaman kebijakan privasi
├── README.md         # Dokumentasi
├── panduan-foto.md   # Panduan mengganti foto placeholder
└── rencana-aksi.md   # Catatan strategi marketing (opsional, bisa dihapus)
```

## Menjalankan Secara Lokal

Karena ini website statis, cukup buka `index.html` di browser. Untuk pengalaman terbaik (agar path relatif dan widget eksternal bekerja), jalankan server statis sederhana:

```bash
# dengan Python
python3 -m http.server 8000

# atau dengan Node (npx)
npx serve
```

Lalu buka `http://localhost:8000`. Koneksi internet diperlukan agar font Google, peta, dan widget review tampil.

## Teknologi

- HTML5, CSS3 (CSS custom properties), JavaScript vanilla
- Google Fonts: Plus Jakarta Sans
- Trustindex (widget Google Reviews, ditempel via embed)
- Google Maps embed untuk lokasi

## Palet Warna

| Warna | Hex | Penggunaan |
|-------|-----|------------|
| Magenta | `#B5006E` | Warna utama, tombol CTA |
| Emas | `#D4A017` | Highlight premium, bintang |
| Navy | `#003049` | Navbar, footer, heading |
| Krem | `#FDF0D5` | Background section terang |
| Biru muda | `#669BBC` | Elemen sekunder |

## Yang Perlu Dikonfigurasi Sebelum Live

Cari kata `GANTI` di dalam kode lalu isi sesuai milik kamu:

1. **`og:url`** (di `<head>` index.html): isi dengan domain asli setelah deploy.
2. **`og:image` & schema `image`**: isi dengan URL foto setelah tersedia.
3. **Google Tag** `AW-XXXXXXXXX` (di `<head>`): dari akun Google Ads, lalu aktifkan dengan menghapus tanda komentar pembungkusnya.
4. **Conversion label** `AW-XXXXXXXXX/YYYYYYYY` (di fungsi `trackWA()`): dari conversion action Google Ads.
5. **Widget Trustindex**: tempel kode embed di container `#ti-reviews-mount` (penanda `<!-- TEMPEL KODE EMBED TRUSTINDEX DI SINI -->`).
6. **Foto**: ganti placeholder bertanda `class="imgph"` dengan foto asli. Lihat `panduan-foto.md`.

## Deploy

Website statis, bisa di-deploy gratis ke Vercel, Netlify, atau Cloudflare Pages.

### Vercel
1. Push repo ini ke GitHub.
2. Import repo di [vercel.com](https://vercel.com).
3. Framework preset: pilih **Other** (tidak perlu build command, output langsung dari root).
4. Deploy.

### Menghubungkan domain sendiri
Setelah deploy, di Vercel buka **Settings → Domains**, tambahkan domain kamu, lalu pasang record DNS yang Vercel berikan (A record + CNAME untuk `www`) di pengaturan DNS tempat kamu beli domain. HTTPS otomatis aktif.

## Kontak Bisnis

- WhatsApp: 082233454580
- Instagram: [@sabtourandtravel](https://instagram.com/sabtourandtravel)
- Email: hendrapras@gmail.com
- Alamat: Jl. Sigura-gura III No.35, Sumbersari, Malang

## Lisensi

Hak cipta © SAB Tour & Travel. Penggunaan kode untuk keperluan internal proyek ini.
