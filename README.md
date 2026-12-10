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
