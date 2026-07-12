# ProcureControl Supabase Version

Versi ini sudah memakai Supabase untuk:
- ambil master barang dari `master_items`
- ambil kategori/budget dari `categories`
- simpan pengajuan ke `procurement_requests`
- update status approval ke `procurement_requests`
- simpan audit ke `audit_logs`

## Cara pakai
1. Pastikan tabel Supabase sudah dibuat dan RLS demo sudah aktif.
2. Buka `index.html` lewat browser/hosting.
3. Login akun simulasi.

## Akun
- pemohon@procurelocal.test / pemohon123
- atasan@procurelocal.test / atasan123
- finance@procurelocal.test / finance123
- procurement@procurelocal.test / procurement123
- admin@procurelocal.test / admin123

## Perbaikan Excel/CSV
Export laporan memakai pemisah titik koma (;) dan UTF-8 BOM agar rapi saat dibuka di Excel Indonesia.
