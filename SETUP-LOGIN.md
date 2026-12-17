# Mengaktifkan login dan sinkronisasi (Supabase, gratis)

1. Buka supabase.com, daftar, lalu **New project**. Pilih region terdekat (Singapore) dan simpan password database.
2. Buka **SQL Editor -> New query**, tempel isi file `supabase-setup.sql`, lalu **Run**.
   Ini membuat tabel `user_data` dengan aturan keamanan: setiap pengguna hanya bisa membaca dan menulis datanya sendiri.
3. Buka **Authentication -> Providers -> Email**: pastikan aktif.
   Supaya pendaftaran langsung bisa dipakai, matikan "Confirm email". Kalau dibiarkan aktif, pengguna harus klik link di email dulu.
4. Buka **Authentication -> URL Configuration**: isi **Site URL** dengan alamat GitHub Pages-mu (https://namakamu.github.io/uang/).
5. Buka **Project Settings -> API Keys**: salin **Project URL** dan kunci **anon (legacy)** atau **publishable**.
6. Di GitHub, buka file `config.js`, klik ikon pensil, tempel kedua nilai itu, lalu Commit.
7. Muat ulang aplikasinya. Di tab Akun akan muncul form Email dan Kata sandi.

Catatan: jangan pernah memakai kunci `service_role` di aplikasi ini.
