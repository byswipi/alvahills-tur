# AlvaHills Villa Malang · Tur Villa

Website tur interaktif satu halaman. Isinya HTML, CSS, dan JavaScript biasa, tanpa build dan tanpa framework.

## Isi folder

```
index.html      halaman + semua data ruangan
img/            foto ruangan, logo, favicon
video/          klip kedatangan per ruang (MP4, tanpa suara)
vercel.json     cache foto & video 7 hari supaya lebih cepat
```

## Deploy ke Vercel

1. Buat repository baru di GitHub, lalu upload **isi** folder ini. `index.html` harus ada di root repo, bukan di dalam subfolder.
2. Buka vercel.com, klik **Add New → Project**, lalu pilih repo tersebut.
3. Framework Preset: **Other**. Build Command dan Output Directory dibiarkan kosong.
4. Klik **Deploy**.

Setiap kali ada perubahan yang di-push ke GitHub, Vercel otomatis deploy ulang.

## Yang sering diubah (semua ada di `index.html`)

- **Nomor WhatsApp & pesan otomatis**: cari `const CONFIG`, ubah `wa` dan `waText`. Nomor yang tampil di panel Info: cari `WhatsApp 0858`.
- **Harga & aturan**: cari `<aside class="sheet info"`. Semua teks harga, check-in, pembayaran, dan pembatalan ada di bawahnya.
- **Klip video**: cari `arrivals:`. Satu klip per ruang. Klip baru masuk ke folder `video/`.
- **Titik di foto**: cari `const SCENES`. Setiap titik punya `x` dan `y` dalam persen dari lebar dan tinggi foto.

## Setelah dapat domain

Tambahkan baris ini di `<head>` supaya link yang dibagikan di WhatsApp muncul dengan gambar. Ganti domainnya dengan domain kamu:

```html
<meta property="og:image" content="https://DOMAIN-KAMU/img/ext-depan-169.jpg">
```
