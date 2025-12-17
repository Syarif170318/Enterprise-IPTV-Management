# ⚡ Quick Start - Upload ke GitHub

## 🎯 Langkah Cepat

### 1. Buat Repository di GitHub
- Login ke GitHub
- Klik **New Repository**
- Nama: `hotel-tv-console`
- Visibility: **Public** (untuk portfolio)
- **JANGAN** centang "Initialize with README"

### 2. Di Terminal/CMD, jalankan:

```bash
# Inisialisasi Git (jika belum)
git init

# Tambahkan remote
git remote add origin https://github.com/YOUR_USERNAME/hotel-tv-console.git

# Tambahkan semua file
git add .

# Commit
git commit -m "Initial commit: Hotel TV Console"

# Push
git branch -M main
git push -u origin main
```

### 3. Selesai! ✅

Repository Anda sudah online di GitHub.

---

## ⚠️ File yang TIDAK akan di-upload (Sudah di-exclude):

✅ `.env` - Environment variables
✅ `api_project/db/connection.php` - Database credentials
✅ `laravel.sql` - Database dump
✅ `vendor/` - Dependencies
✅ `node_modules/` - NPM packages
✅ File log dan cache

---

## 📝 File yang Sudah Dibuat untuk Portfolio:

1. **README.md** - Dokumentasi utama
2. **PORTFOLIO.md** - Detail project untuk portfolio
3. **GITHUB_SETUP.md** - Panduan lengkap
4. **LICENSE** - MIT License
5. **.gitignore** - Sudah di-update untuk exclude file sensitif
6. **connection.php.example** - Template untuk database config

---

## 🔒 Security Check

Sebelum push, pastikan:
- [ ] Tidak ada credentials di code
- [ ] File `.env` tidak ter-commit
- [ ] File `connection.php` tidak ter-commit

Cek dengan:
```bash
git status
```

---

## 📸 Tips untuk Portfolio

1. **Tambahkan Screenshots** di README.md
2. **Update Author Info** di README.md
3. **Tambahkan Topics** di GitHub:
   - `laravel`
   - `vuejs`
   - `iptv`
   - `full-stack`
   - `portfolio`

4. **Update Description** di GitHub:
   ```
   🏨 Hotel TV Console - Full-stack IPTV management system built with Laravel & Vue.js
   ```

---

**Selamat! Proyek Anda siap untuk portfolio! 🚀**

