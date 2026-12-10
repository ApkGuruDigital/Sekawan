# SEKAWAN Starter — v1.0

Starter awal aplikasi **SEKAWAN — Smart School Ecosystem**.

## Isi paket
- `index.html` — antarmuka dashboard responsif, menu modul, mode demo, dan login Supabase Auth.
- `supabase_schema.sql` — skema database awal dan Row Level Security (RLS).
- `README.md` — panduan pemasangan.

## 1. Jalankan database di Supabase
1. Buat project baru di https://supabase.com.
2. Buka **SQL Editor**.
3. Salin seluruh isi `supabase_schema.sql`.
4. Jalankan query.
5. Periksa tabel di **Table Editor**.

Skema ini merupakan fondasi awal. Modul-modul lain (surat, jurnal, asesmen, transaksi, aset, perpustakaan, rapor, dan seterusnya) perlu ditambahkan melalui migrasi database berikutnya sebelum digunakan secara operasional.

## 2. Hubungkan HTML ke Supabase
Buka `index.html`, cari bagian:

```js
const SUPABASE_URL = "https://YOUR-PROJECT.supabase.co";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
```

Ganti dengan:
- Project URL dari **Supabase > Project Settings > API**.
- Publishable/anon key dari halaman API Keys.

Gunakan hanya publishable/anon key di browser. **Jangan pernah memasukkan `service_role` key** ke HTML, GitHub, atau aplikasi mobile.

## 3. Buat akun dan profil sekolah
Untuk uji coba awal:
1. Buat akun pengguna melalui Supabase Authentication.
2. Buat satu baris data pada tabel `tenants`.
3. Buat baris `profiles` dengan `id` sama dengan UUID pengguna dari Auth, `tenant_id` berisi UUID tenant, `full_name`, dan `role` misalnya `school_admin`.

Pembuatan tenant dan profil awal sebaiknya dilakukan melalui Supabase SQL Editor atau backend/admin workflow tepercaya. Jangan membuka pendaftaran bebas yang dapat membuat tenant sembarangan.

## 4. Upload ke GitHub
1. Buat repository baru, misalnya `sekawan-school`.
2. Upload `index.html`, `supabase_schema.sql`, dan `README.md`.
3. Buka **Settings > Pages**.
4. Pilih deploy dari branch `main`, folder `/root`.
5. Simpan. GitHub Pages akan menerbitkan website.

Alternatif: gunakan Vercel atau Netlify untuk deployment produksi dan domain sendiri.

## 5. Batasan starter ini
- Dashboard dapat dibuka dalam mode demo.
- Login memakai Supabase Auth email/password setelah konfigurasi.
- Dashboard mencoba membaca jumlah siswa, guru, dan kelas dari Supabase.
- Halaman modul lain saat ini merupakan kerangka navigasi/UI, belum menjadi formulir CRUD lengkap.
- Skema SQL yang disediakan belum mencakup seluruh modul blueprint.
- Angka contoh pada mode demo bukan data sekolah nyata.

## 6. Sebelum produksi
- Tambahkan seluruh tabel dan alur CRUD modul.
- Lengkapi RLS untuk setiap tabel dan storage bucket.
- Buat backend tepercaya untuk provisioning tenant, lisensi, dan role.
- Uji isolasi data antar sekolah.
- Siapkan backup, monitoring, audit log, kebijakan privasi, dan pemulihan.
- Lakukan uji keamanan dan uji beban.
- Hindari menyimpan data sensitif anak sebelum kontrol keamanan dan kepatuhan ditinjau.

**SEKAWAN — Satu Sekolah, Satu Sistem, Satu Tujuan.**
