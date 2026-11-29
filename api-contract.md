# Kontrak API Modul 7 POS (usulan FE, untuk disepakati dengan BE)

Status: **USULAN**. BE boleh mengubah selama disepakati bersama dan FE diberi tahu.

## Ketentuan umum
- Base path: `/api/m7/v1`
- Format: JSON. Tanggal `YYYY-MM-DD`. Waktu ISO 8601 dengan zona (`2026-10-05T09:18:00+07:00`). **FE yang memformat tampilan** ("5 Okt 2026, 09.18 WIB").
- Angka uang berupa bilangan bulat rupiah (`125000`), bukan teks.
- Peran pengguna diambil server dari sesi atau token (modul pengguna Kelas A). Peran: `Supervisor`, `Kasir`, `Manajer`.
- Nilai tetap (harus sama persis dengan B1):
  - status transaksi: `lunas`, `void`
  - metode bayar: `Tunai`, `QRIS`, `Transfer`
  - status shift: `terbuka`, `tertutup`
  - format nomor: `POS-261005-001` (transaksi), `SHF-261005-001` (shift)

### Format galat (seragam)
```json
{ "kode": "VOID_GANDA", "pesan": "Transaksi sudah di-void" }
```
FE menampilkan `pesan` langsung ke pengguna.

| Kode | HTTP | Pesan yang dipakai FE |
|---|---|---|
| `ALASAN_WAJIB` | 400 | Alasan void wajib diisi. Jelaskan penyebab pembatalan. |
| `TIDAK_BERHAK` | 403 | Void hanya untuk Supervisor. |
| `VOID_GANDA` | 409 | {id} sudah dibatalkan. Transaksi tidak dapat di-void lagi. |
| `TRANSAKSI_TIDAK_DITEMUKAN` | 404 | Transaksi tidak ditemukan. |
| `KAS_TIDAK_VALID` | 400 | Isi kas dengan angka nol atau lebih, misalnya 500000. |
| `SHIFT_SUDAH_TERBUKA` | 409 | Kasir ini masih punya shift terbuka. |
| `SHIFT_TERTUTUP` | 409 | Shift sudah tertutup. Buka shift baru sebelum membuat transaksi. |
| `RENTANG_TANGGAL_TIDAK_VALID` | 400 | Tanggal akhir tidak boleh sebelum tanggal awal. |

---

## 1. Daftar transaksi (+ kartu statistik)
`GET /sales?tanggal=2026-10-05&status=lunas|void&q=POS-26&page=1&perPage=10`

Semua parameter opsional. Urutan: terbaru dulu.
```json
{
  "ringkasan": { "total": 10, "lunas": 9, "void": 1 },
  "page": 1, "perPage": 10, "totalData": 10,
  "data": [
    { "id": "POS-261005-010", "waktu": "2026-10-05T13:20:00+07:00", "kasir": "Rani K.",
      "metodeBayar": "Tunai", "total": 85000, "status": "lunas" }
  ]
}
```
`ringkasan` dihitung untuk `tanggal` yang dipilih (sebelum filter status dan pencarian).

## 2. Detail transaksi + jejak audit
`GET /sales/{id}`
```json
{
  "id": "POS-261005-001", "waktu": "2026-10-05T09:12:00+07:00",
  "kasir": "Rani Kusumawati", "shiftId": "SHF-261005-001",
  "metodeBayar": "Tunai", "status": "void", "total": 75000,
  "items": [ { "nama": "Kopi susu", "jumlah": 3, "harga": 25000 } ],
  "void": { "oleh": "Dimas Prakoso", "peran": "Supervisor",
            "waktu": "2026-10-05T09:18:00+07:00", "alasan": "Transaksi tercatat dua kali." }
}
```
`void` bernilai `null` bila transaksi belum di-void.

## 3. Void transaksi (US1)
`POST /sales/{id}/void` (hanya `Supervisor`)
```json
{ "alasan": "Transaksi tercatat dua kali." }
```
Aturan:
1. Peran bukan Supervisor, tolak `403 TIDAK_BERHAK`.
2. Status sudah `void`, tolak `409 VOID_GANDA`, status tetap.
3. `alasan` kosong atau hanya spasi, tolak `400 ALASAN_WAJIB`, status tidak berubah.
4. Berhasil: status `void`, simpan pelaku, waktu, alasan. Respons `200` berisi detail transaksi seperti nomor 2.
5. Transaksi void **tidak dihitung** di rekap, ringkasan, dan kas shift.
6. Sediakan data void (nomor transaksi dan item) untuk B4 / M9-US2 (US1-T7).

## 4. Shift (US2)
**Shift saat ini milik kasir yang login:** `GET /shifts/current`, `404` jika tidak ada shift terbuka.

**Buka shift:** `POST /shifts` (hanya `Kasir`)
```json
{ "kasAwal": 500000 }
```
- `kasAwal` harus bilangan bulat ≥ 0, jika tidak `400 KAS_TIDAK_VALID`.
- Kasir sudah punya shift terbuka, tolak `409 SHIFT_SUDAH_TERBUKA`.
- Transaksi baru oleh kasir itu otomatis tersimpan dengan `shiftId` shift terbuka.

**Tutup shift:** `POST /shifts/{id}/close` (hanya `Kasir` pemilik shift)
```json
{ "kasFisik": 790000 }
```
Respons dan bentuk `GET /shifts/current`:
```json
{
  "id": "SHF-261005-001", "kasir": "Rani Kusumawati", "status": "tertutup",
  "waktuBuka": "2026-10-05T08:00:00+07:00", "waktuTutup": "2026-10-05T14:00:00+07:00",
  "kasAwal": 500000, "penjualanTunai": 300000, "kasDiharapkan": 800000,
  "kasFisik": 790000, "selisih": -10000,
  "transaksiLunas": 9, "transaksiVoid": 1,
  "penjualanPerMetode": [
    { "metode": "Tunai", "jumlah": 3, "total": 300000 },
    { "metode": "QRIS", "jumlah": 3, "total": 450000 },
    { "metode": "Transfer", "jumlah": 3, "total": 250000 } ]
}
```
Rumus: `selisih = kasFisik − (kasAwal + penjualanTunai)`, dengan `penjualanTunai` hanya transaksi **Tunai** berstatus **lunas** pada shift itu. Negatif berarti kurang. Saat shift masih terbuka `kasFisik`, `selisih`, `waktuTutup` bernilai `null`.

**Blokir transaksi:** pembuatan transaksi (`POST /sales`, milik B1) untuk shift tertutup atau kasir tanpa shift terbuka ditolak `409 SHIFT_TERTUTUP`.

## 5. Rekap penjualan harian (US3)
`GET /sales/daily-recap?tanggal=2026-10-05`
```json
{
  "tanggal": "2026-10-05", "totalPenjualan": 1000000, "transaksiLunas": 9, "totalDiskon": 20000,
  "perMetodeBayar": [
    { "metode": "Tunai", "jumlah": 3, "total": 300000 },
    { "metode": "QRIS", "jumlah": 3, "total": 450000 },
    { "metode": "Transfer", "jumlah": 3, "total": 250000 } ]
}
```
Hanya transaksi `lunas`. **Tanggal tanpa transaksi tetap `200`** dengan semua angka `0` (bukan galat). `perMetodeBayar` selalu memuat ketiga metode.

## 6. Ringkasan penjualan untuk dashboard (US4)
`GET /sales/summary?from=2026-10-01&to=2026-10-07`

Jika `to` < `from`, `400 RENTANG_TANGGAL_TIDAK_VALID`.
```json
{
  "periode": { "awal": "2026-10-01", "akhir": "2026-10-07" },
  "totalPenjualan": 7400000, "jumlahTransaksi": 69, "rataRataTransaksi": 107246,
  "perMetodeBayar": [
    { "metode": "Tunai", "jumlah": 21, "total": 2200000 },
    { "metode": "QRIS", "jumlah": 29, "total": 3600000 },
    { "metode": "Transfer", "jumlah": 19, "total": 1600000 } ],
  "perHari": [
    { "tanggal": "2026-10-01", "total": 900000 },
    { "tanggal": "2026-10-02", "total": 1050000 } ]
}
```
- `perHari` memuat **setiap tanggal** dalam rentang (hari tanpa penjualan bernilai `0`). Layar butuh ini untuk grafik.
- Hanya transaksi `lunas`.

---

## Pertanyaan terbuka (mohon dijawab BE)
1. Bagaimana FE mengirim identitas pengguna (token di header `Authorization` atau cookie sesi)?
2. Apakah peran Supervisor sudah ada di modul pengguna Kelas A? Bila belum, siapkan peran sementara.
3. Apakah nama field dan status sudah cocok dengan B1 (`lunas`/`void`, `Tunai`/`QRIS`/`Transfer`)?
4. Alamat server uji dan apakah CORS sudah mengizinkan `http://127.0.0.1:5500`.
5. Format data void untuk B4 (nomor transaksi dan item) disepakati dengan B4.
