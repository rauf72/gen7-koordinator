# Dashboard Koordinator GEN7 Academy (pembungkus Vercel)

Halaman ini hanya "pintu depan". Aplikasinya tetap berjalan di Google Apps Script
(Dashboard Koordinator) dan ditampilkan di dalam bingkai.

## Mengatur
1. Deploy Dashboard Koordinator di Apps Script sebagai Web app
   (Execute as: Me, Who has access: Anyone). Salin URL yang berakhiran `/exec`.
2. Buka `index.html`, ganti `TEMPEL_URL_EXEC_DI_SINI` dengan URL tersebut.
3. Push ke GitHub, lalu di Vercel: Add New > Project > pilih repo ini > Deploy
   (Framework Preset: Other, tanpa build command).

## Tombol "Layar penuh"
Di HP (terutama iPhone/Safari), sesi login di dalam bingkai kadang tidak tersimpan
sehingga koordinator diminta login ulang. Tombol di sudut kanan bawah dan tombol
"Buka Layar Penuh" di halaman login membuka URL `/exec` langsung tanpa bingkai.

Bila URL Web App berubah (deployment baru, bukan "New version"), cukup ganti
`URL_WEB_APP` di `index.html` lalu push ulang.
