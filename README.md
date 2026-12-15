# WebLaundry-Demo

Landing page demo untuk layanan laundry antar-jemput, bermerek netral (`[Brand Anda]`).

- Satu file `index.html` (HTML, CSS, JS), tanpa proses build.
- Dua bahasa (EN/ID), kalkulator harga per kg, tombol pesan via WhatsApp dengan pesan terisi otomatis.
- Gelembung sabun 3D (Three.js dari jsDelivr). Kalau WebGL tidak tersedia, otomatis diganti gelembung CSS.

## Mengganti merek dan data

Ubah objek `SITE` di bagian bawah `index.html`:

```js
const SITE = {
  brand: "[Brand Anda]",
  whatsapp: "62xxxxxxxxxx",
  areas: [...],
  tiers: [...]   // jam, harga per kg, minimum kg
};
```

Teks EN/ID ada di objek `I18N` tepat di bawahnya.

## Kredit media

- Foto: Unsplash (Unsplash License), ditautkan langsung dari images.unsplash.com.
- Video `assets/drum.mp4`: Pixabay (Pixabay Content License), "Laundry in a washing machine" oleh iha31.
- Video tambahan di `assets/` (`iron`, `line`, `beach`, `film`): Pixabay (Pixabay Content License), dikompres dan dipotong untuk web.
- Galeri geser (Three.js) memakai foto Unsplash yang sama, dimuat langsung dari images.unsplash.com.
- Scroll memakai scroll bawaan browser (tanpa Lenis).

## Versi sebelumnya (untuk undo)
Setiap kali index.html diganti, versi lama disimpan sebagai file di folder yang sama (supaya path assets tetap jalan):
- `index-rev2.html`: revisi 2 (ada video band yang membesar saat scroll + Lenis)
- `index-rev3.html`: revisi 3 (galeri grid melengkung, scroll normal, tanpa video band)
- `index-rev4.html`: revisi 4 (nuansa Bali, teks premium, harga -5rb, animasi paket)
- `index-rev5.html`: revisi 5 (tanpa kotak kosong di galeri, tombol Order mobile diberi border, masih ada bunga besar di hero)
- `index-rev6.html`: revisi 6 (bunga besar di hero dihapus; ada bug angka kg tidak berubah)
- `index-rev7.html`: revisi 7 (bug angka kg diperbaiki, ID ganda dihapus)
- `index-rev8.html`: revisi 8 (garis pemisah harga dirapikan; sebelum optimasi performa)
- `index-rev9.html`: revisi 9 (optimasi performa; di HP galeri hanya bisa digeser horizontal)
- `index-rev10.html`: revisi 10 (galeri vertikal di HP; foto galeri masih resolusi rendah)
- `index-rev11.html`: revisi 11 (foto galeri 640px tanpa antialias; terlihat pecah/bergerigi)
- `index-rev12.html`: revisi 12 (galeri resolusi standar 520px, antialias aktif; nama paket 6 jam masih "Select")
- `index-rev13.html`: revisi 13 (chip Fastest masih menempel di samping nama paket)
- `index-rev14.html`: revisi 14 (chip Fastest di baris sendiri di bawah nama, rata kiri + kilau; ruang kosong atas judul harga dikurangi; "hour" di bawah angka; "Standard 6-hour care"; galeri 1,75x desktop / 1,25x HP)
- `index.html`: revisi 15 (terkini: sama dengan rev14 + kerangka tracking kampanye iklan di dalam skrip, MATI secara bawaan (`TRACKING.enabled:false`), tampilan tidak berubah)
Untuk undo: salin isi `index-revN.html` ke `index.html` (atau minta Claude melakukannya). Aset video/foto lama tetap ada.
