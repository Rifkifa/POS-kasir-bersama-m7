# Array Business Hub · Modul 7 POS (Kelompok B2) · Front End

Sisi Point of Sale untuk void transaksi, shift kasir, rekap penjualan harian, dan ringkasan penjualan untuk dashboard.

## Menjalankan
1. Buka folder ini di VS Code.
2. Instal ekstensi **Live Server** (Ritwick Dey).
3. Klik kanan `index.html` lalu pilih **Open with Live Server**.

Tanpa ekstensi: klik dua kali `index.html` (font Google butuh internet, tanpa itu memakai font bawaan sistem).

## Struktur
| File | Isi |
|---|---|
| `index.html` | Kerangka halaman |
| `style.css` | Seluruh tampilan (mode terang dan gelap, responsif) |
| `app.js` | Data contoh, aturan bisnis simulasi, halaman, router |
| `docs/api-contract.md` | **Kontrak API yang diusulkan FE untuk BE** |

## Layar yang sudah ada
- Transaksi: daftar, kartu statistik, filter, detail, jejak audit
- Void: dialog konfirmasi, alasan wajib, penolakan Kasir (403), void ganda (409)
- Shift kasir: buka, berjalan, tutup (selisih kas dihitung langsung), tertutup
- Rekap penjualan harian per metode bayar
- Ringkasan penjualan untuk dashboard (grafik per hari, metode bayar, galat 400)

Ganti peran lewat dropdown **Peran** di bar atas (Supervisor, Kasir, Manajer) untuk menguji hak akses.

## Status
Semua data masih **DATA CONTOH** di dalam `app.js`. Belum ada pemanggilan API.

Fungsi yang nanti diganti dengan `fetch` ke backend (bagian "Aksi bisnis" dan halaman di `app.js`):

| Fungsi | Endpoint |
|---|---|
| `pageTx` | `GET /sales` |
| `pageDetail` | `GET /sales/{id}` |
| `confirmVoid` | `POST /sales/{id}/void` |
| `bukaShift` | `POST /shifts` |
| `tutupShift` | `POST /shifts/{id}/close` |
| `pageRekap` | `GET /sales/daily-recap` |
| `pageRingkas` | `GET /sales/summary` |

Detail request, respons, dan galat ada di [docs/api-contract.md](docs/api-contract.md).

## Catatan untuk BE
- Aturan bisnis (hak akses void, void ganda, selisih kas) di FE hanya simulasi. **Server yang harus menjamin.**
- Jika bentuk respons berbeda dari kontrak, kabari FE supaya `app.js` disesuaikan.
- Alamat Live Server `http://127.0.0.1:5500` perlu diizinkan di **CORS**.
