# 🎂 Website Ulang Tahun Lixie - Clean Version

## ✅ Yang Sudah Diperbaiki

1. ✅ Floating badge "Made with Emergent" sudah dihapus
2. ✅ Script emergent-main.js dan visual edit sudah dihapus  
3. ✅ Craco config sudah dibuat untuk kompatibilitas build
4. ✅ Title sudah diubah menjadi "Happy Birthday Lixie"
5. ✅ "Made with 💙 by RYZEN" tetap dipertahankan di halaman Closing

## 🚀 Cara Deploy ke Netlify

### Opsi 1: Via GitHub (Recommended)

1. **Upload ke GitHub:**
   - Buka https://github.com dan buat repository baru
   - Upload semua file dari folder ini (kecuali node_modules)
   - Pastikan folder `public/music/` berisi semua file MP3

2. **Connect ke Netlify:**
   - Buka https://app.netlify.com
   - Klik "Add new site" → "Import an existing project"
   - Pilih repository GitHub kamu
   - **Build settings:**
     - Build command: `yarn build`
     - Publish directory: `build`
   - Klik "Deploy site"

### Opsi 2: Drag & Drop Manual

1. **Build dulu:**
   ```bash
   yarn install
   yarn build
   ```

2. **Deploy:**
   - Buka https://app.netlify.com/drop
   - Drag & drop folder `build/` yang baru dibuat

## 📦 File Musik

Pastikan file-file MP3 ini ada di folder `public/music/`:
1. menerima-luka.mp3
2. bersenja-gurau.mp3
3. dirimu-yang-dulu.mp3
4. mistletoe.mp3
5. 18.mp3
6. trouble.mp3
7. payphone.mp3
8. perfect.mp3
9. where-we-are.mp3
10. kota-ini.mp3
11. masa-ini.mp3
12. 8-letters.mp3

## 🔐 Password

Password default: **22122024**

Untuk mengubah, edit file `src/pages/LockScreen.js` baris 36.

## 📝 Catatan Penting

- File `_redirects` sudah ada di `public/` untuk mendukung routing React Router
- Craco config sudah dibuat untuk path alias `@/`
- Semua script Emergent sudah dihilangkan
- Website siap untuk production deployment

## 💙 Made with 💙 by RYZEN

Website ini dibuat dengan cinta untuk Lixie. Semoga suka ya! 🎉✨
