# ShinWon Song Request — Vercel

Salinan Vercel dari aplikasi request lagu QRIS. **Satu lagu Rp5.000**, request auto-approved sementara, bukti bayar opsional.

## Stack dan catatan penting

- Hosting frontend dan API: Vercel.
- Penyimpanan: Neon Serverless PostgreSQL (Vercel Marketplace / integrasi Neon). Data request persisten.
- Dependensi resmi Vercel KV/Redis tidak dipakai karena layanan Vercel KV lama telah digantikan integrasi Redis pihak ketiga. Untuk data relasional request dan bukti, Postgres lebih sesuai.
- Tabel `song_requests` dibuat otomatis saat API pertama dipanggil. Connection string pooled disediakan melalui `POSTGRES_URL`.
- Waktu request disimpan pada `created_at` sebagai `TIMESTAMPTZ` dan ditampilkan di panel operator dalam zona waktu WIB (`Asia/Jakarta`). Data waktu tetap menyimpan timestamp absolut beserta zona waktunya.

## Deploy

1. Push folder project ini ke repository GitHub baru, atau jalankan `vercel` dari folder ini.
2. Di Vercel, import project/repository dan pilih framework **Other**.
3. Tambahkan database Neon Postgres melalui Vercel Marketplace, atau buat database Neon lalu set connection string pooled-nya ke environment variable `POSTGRES_URL`.
4. Set environment variables Vercel:
   - `POSTGRES_URL` — pooled connection string PostgreSQL, termasuk SSL.
   - `ADMIN_PASSWORD` — password kuat untuk `/admin.html`.
   - `PRICE_PER_REQUEST` — opsional, default `5000`.
5. Deploy. Vercel melayani `public/` sebagai static assets dan `api/[...route].js` sebagai serverless API.

## Development lokal

```bash
npm install
Copy-Item .env.example .env.local
# Isi POSTGRES_URL dan ADMIN_PASSWORD di .env.local
npm start
```

Buka URL lokal yang ditampilkan Vercel CLI. Jangan jalankan `node src/server.js`; salinan Vercel menggunakan serverless function.

## Database

Skema dibuat otomatis:

```sql
CREATE TABLE song_requests (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  song TEXT NOT NULL,
  artist TEXT NOT NULL DEFAULT '',
  youtube_url TEXT NOT NULL DEFAULT '',
  message TEXT NOT NULL DEFAULT '',
  amount INTEGER NOT NULL,
  status TEXT NOT NULL DEFAULT 'CONFIRMED',
  payment_proof TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  confirmed_at TIMESTAMPTZ
);
```

## QRIS dan alur request

QRIS statis ada di `public/assets/qris.jpg`. Browser mengirim request ke API; sementara ini API langsung memberi status `CONFIRMED`. Upload bukti bersifat opsional dan tidak memverifikasi transaksi QRIS. **Jangan menganggap status sebagai bukti pembayaran yang valid** sebelum auto-approve dimatikan atau ditambahkan verifikasi manual/otomatis.

## Catatan deployment

- Endpoint API memakai serverless function tunggal (`api/[...route].js`).
- Bukti disimpan sebagai data URL di Postgres; batas upload dibuat sekitar 2 MB untuk menjaga payload dan ukuran row tetap wajar.
- `ADMIN_PASSWORD` tidak punya fallback default di serverless; wajib diatur sebelum membuka panel admin.
- Jangan commit `.env.local` atau kredensial database ke Git.
