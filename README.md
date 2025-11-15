# Digit Input App

Aplikasi Vue 3 untuk input angka 3 digit dengan fitur PWA (Progressive Web App).

## Fitur

- Input angka 0-9 dengan tampilan kalkulator
- Panel 3 digit seperti jam digital
- Penyimpanan data di local storage (maksimal 100 data terbaru)
- Tampilan riwayat input dengan swipe gesture
- Mobile-first design (portrait orientation)
- Dapat diinstall sebagai PWA

## Instalasi

```bash
npm install
```

## Development

```bash
npm run dev
```

## Build

```bash
npm run build
```

## Menghasilkan Ikon PWA

Untuk menghasilkan ikon PWA yang diperlukan:
1. Buka file `public/generate-icons.html` di browser
2. Klik kanan pada setiap canvas dan simpan sebagai:
   - `pwa-192x192.png` (192x192)
   - `pwa-512x512.png` (512x512)
   - `apple-touch-icon.png` (180x180)

Atau buat ikon sendiri dengan ukuran yang sesuai dan simpan di folder `public/`.

## Cara Menggunakan

1. Tekan angka 0-9 untuk input
2. Panel akan menampilkan 3 angka terakhir yang diketik
3. Tekan DEL untuk menghapus angka terakhir
4. Tekan ENTER untuk menyimpan 3 angka ke local storage
5. Swipe ke kanan atau tekan tombol menu untuk melihat riwayat

