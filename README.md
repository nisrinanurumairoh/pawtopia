# Pawtopia — Pet Supplies E-commerce

Website demo e-commerce kebutuhan anjing dan kucing. Dibuat dengan HTML, CSS, dan JavaScript (tanpa framework/build step), dengan desain mobile-first.

## Fitur
- Katalog produk, tombol kategori yang dapat diklik untuk memfilter dan mengarahkan tampilan ke daftar barang, pencarian, dan pengurutan harga.
- Keranjang dan checkout.
- Simulasi pembayaran: transfer bank, e-wallet, dan COD, termasuk input nama bank/provider, nomor rekening/akun, dan nama pemilik yang tersimpan serta tampil di detail pesanan.
- Pilihan ekspedisi dan ongkir simulasi.
- Riwayat pesanan pelanggan.
- Dashboard admin: ringkasan penjualan, tambah/hapus produk, ubah status pembayaran, status pengiriman, dan nomor resi.
- Data demo disimpan di LocalStorage browser.

## Menjalankan di komputer
1. Ekstrak folder/ZIP.
2. Buka `index.html` di browser. Untuk pengalaman terbaik, jalankan dengan ekstensi Live Server di VS Code.

## Login admin demo
- Username: `admin`
- Password: `pawtopia123`

## Deploy ke Netlify
1. Buat repository GitHub baru, misalnya `pawtopia`.
2. Upload `index.html`, `README.md`, dan `netlify.toml` ke repository.
3. Login ke Netlify, pilih **Add new site → Import an existing project**.
4. Hubungkan GitHub dan pilih repository `pawtopia`.
5. Build command: kosongkan / tidak perlu diisi.
6. Publish directory: `.` (root).
7. Klik Deploy.

Alternatif cepat: drag-and-drop folder hasil ekstrak ke Netlify Drop.

## Catatan penting
Ini adalah prototipe front-end untuk tugas kuliah. Pembayaran, ekspedisi, dan nomor resi masih simulasi; belum terhubung ke payment gateway, API kurir, database server, atau sistem autentikasi produksi. Data LocalStorage hanya tersimpan pada browser/perangkat yang digunakan. Untuk versi produksi, gunakan backend, database, autentikasi aman, dan integrasi resmi penyedia pembayaran/pengiriman.
