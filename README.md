# ADMINISTRASI KELAS DIGITAL — Fondasi Tahap 1

Paket ini adalah fondasi awal aplikasi mandiri berbasis Cloudflare Workers + D1.

## Yang sudah tersedia
- Halaman login dan pembuatan akun administrator pertama.
- Database sekolah, pengguna, sesi, kelas, siswa, dan wali.
- Pemisahan data berdasarkan `school_id`.
- API autentikasi, identitas kelas, dan data siswa.
- Dashboard ringkasan jumlah kelas dan siswa.
- Navigasi seluruh modul administrasi sebagai kerangka awal.

## Yang belum selesai
Modul orang tua/wali, pengurus kelas, jadwal, piket, catatan, kegiatan, mutasi, impor/ekspor Excel, dan cetak PDF masih menjadi pekerjaan tahap berikutnya. Menu yang belum aktif diberi pemberitahuan, bukan tombol palsu.

## Persiapan deployment
1. Buat akun Cloudflare dan pasang Node.js + Wrangler pada komputer.
2. Ekstrak ZIP ini.
3. Jalankan `npm install -g wrangler`, lalu `wrangler login`.
4. Buat database: `npx wrangler d1 create administrasi-kelas-digital-db`.
5. Salin `database_id` dari hasil perintah ke `wrangler.toml`, mengganti `GANTI_DENGAN_DATABASE_ID`.
6. Terapkan skema: `npx wrangler d1 migrations apply administrasi-kelas-digital-db --remote`.
7. Deploy: `npx wrangler deploy`.
8. Buka URL Worker. Buat akun administrator pertama melalui formulir setup.

## Catatan keamanan dan operasional
- Gunakan HTTPS (URL `workers.dev` sudah HTTPS).
- Simpan kredensial administrator dengan aman.
- Lakukan backup D1 secara berkala.
- Untuk penggunaan produksi, tambahkan pembatasan percobaan login, kebijakan pemulihan akun, audit log, dan pengujian keamanan sebelum menyimpan data siswa nyata.
- Jangan masukkan data pribadi siswa sebelum deployment dan pengamanan produksi diverifikasi.
