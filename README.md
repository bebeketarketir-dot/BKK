# Bebek Goreng Ketar Ketir (Vercel)
1. Upload folder ini ke repo GitHub, lalu di Vercel: Add New > Project > import repo. Framework Preset: Other.
2. Di project Vercel: Storage > tambah Neon (Postgres). DATABASE_URL terisi otomatis.
3. Buka SQL Editor Neon, jalankan isi db/schema.sql (sekali saja).
4. Settings > Environment Variables: tambah ADMIN_PASSWORD (buat yang kuat).
5. Deployments > Redeploy. Halaman pengelola ada di /admin.

QRIS/rekening: ubah BAYAR di public/js/menu.js.
Catatan: batas jumlah permintaan (rate limit) dari Netlify tidak ikut pindah. Aktifkan di Vercel Firewall untuk /api/orders dan /api/admin.
