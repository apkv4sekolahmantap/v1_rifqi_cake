# Instalasi Rifqi Cake

## A. Backend (Google Apps Script)
1. Buka script.google.com, buat proyek baru, tempel isi `Kode.gs`, simpan.
2. Pilih fungsi `setupAppEnvironment`, klik **Run**, beri izin.
3. Buka **Execution log**: catat PIN kasir dan admin (hanya tampil sekali), buka link spreadsheet.
4. Isi sheet `Produk` (ID unik, Status_Stok: Tersedia/Habis) dan `Pengaturan` (QRIS statis, rekening).
5. **Deploy > New deployment > Web app**. Execute as: Me. Who has access: Anyone. Salin URL `/exec`.

## B. Frontend (GitHub Pages)
1. Ekstrak ZIP. Ganti isi `js/config.js` dengan URL `/exec`.
2. Buat repository **Public** kosong di GitHub (tanpa README).
3. Buka terminal **di folder yang berisi index.html**, lalu:

       git init
       git add .
       git commit -m "Upload pertama"
       git branch -M main
       git remote add origin https://github.com/USERNAME/rifqi-cake.git
       git push -u origin main

   Saat diminta password, pakai Personal Access Token (scope `repo`).
4. **Settings > Pages**: branch `main`, folder `/ (root)`.

## Alamat
- Pelanggan (jadikan QR): `https://USERNAME.github.io/rifqi-cake/`
- Kasir: tambahkan `?kasir` di belakang alamat.

## Uji sebelum dipakai
Pesan dari HP, scan QRIS dan pastikan nama merchant serta nominalnya benar (jangan bayar dulu jika ragu), lalu proses di kasir.
