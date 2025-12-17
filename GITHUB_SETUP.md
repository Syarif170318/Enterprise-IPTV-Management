# 🚀 Panduan Upload Project ke GitHub

Panduan lengkap untuk mengupload proyek Hotel TV Console ke GitHub sebagai portfolio.

## ⚠️ PENTING: Sebelum Upload

Pastikan file-file berikut **TIDAK** di-commit ke GitHub:
- ✅ `.env` - Sudah di-exclude di `.gitignore`
- ✅ `api_project/db/connection.php` - Sudah di-exclude
- ✅ `laravel.sql` - Sudah di-exclude
- ✅ File credentials lainnya

## 📋 Langkah-langkah

### 1. Persiapan

#### A. Pastikan Git sudah terinstall
```bash
git --version
```

Jika belum terinstall, download di: https://git-scm.com/downloads

#### B. Cek status file yang akan di-commit
```bash
git status
```

Pastikan file sensitif tidak muncul di list.

### 2. Inisialisasi Git Repository (Jika Belum Ada)

```bash
# Jika belum ada .git folder
git init

# Tambahkan remote repository
git remote add origin https://github.com/yourusername/hotel-tv-console.git
```

### 3. Tambahkan File ke Staging

```bash
# Tambahkan semua file (kecuali yang di .gitignore)
git add .

# Atau tambahkan file spesifik
git add README.md
git add PORTFOLIO.md
git add .gitignore
# ... dst
```

### 4. Commit Perubahan

```bash
git commit -m "Initial commit: Hotel TV Console - IPTV Management System"
```

**Tips untuk commit message:**
- Gunakan commit message yang jelas dan deskriptif
- Contoh: `"Add: CMS module with page builder"`
- Contoh: `"Fix: Order processing bug"`
- Contoh: `"Update: README documentation"`

### 5. Push ke GitHub

#### A. Buat Repository di GitHub
1. Login ke GitHub
2. Klik tombol **"New"** atau **"+"** → **"New repository"**
3. Isi:
   - **Repository name:** `hotel-tv-console`
   - **Description:** `IPTV Management System for Hotel Environments`
   - **Visibility:** Pilih **Public** (untuk portfolio) atau **Private**
   - **JANGAN** centang "Initialize with README" (karena sudah ada)
4. Klik **"Create repository"**

#### B. Push ke GitHub

```bash
# Set branch utama (jika belum)
git branch -M main

# Push ke GitHub
git push -u origin main
```

**Jika ada error authentication:**
- Gunakan Personal Access Token (PAT)
- Atau setup SSH key

### 6. Verifikasi

1. Buka repository di GitHub: `https://github.com/yourusername/hotel-tv-console`
2. Pastikan semua file sudah ter-upload
3. Pastikan file sensitif **TIDAK** ada di repository

## 🔒 Security Checklist

Sebelum push, pastikan:

- [ ] File `.env` tidak ada di repository
- [ ] File `api_project/db/connection.php` tidak ada (hanya `.example`)
- [ ] File `laravel.sql` tidak ada
- [ ] Tidak ada credentials hardcoded di code
- [ ] Tidak ada API keys di code
- [ ] File `.gitignore` sudah benar

## 📝 Tips untuk Portfolio

### 1. Update README.md
- Tambahkan screenshots aplikasi
- Update author information
- Tambahkan demo link (jika ada)

### 2. Tambahkan Topics/Tags
Di GitHub repository, tambahkan topics:
- `laravel`
- `vuejs`
- `iptv`
- `hotel-management`
- `full-stack`
- `websocket`
- `portfolio`

### 3. Buat GitHub Pages (Optional)
Untuk showcase yang lebih menarik:
```bash
# Buat branch gh-pages
git checkout -b gh-pages
git push origin gh-pages
```

### 4. Tambahkan License
Buat file `LICENSE` (MIT License recommended untuk portfolio)

### 5. Update Repository Description
Di GitHub, update description dengan:
```
🏨 Hotel TV Console - Full-stack IPTV management system built with Laravel & Vue.js. Features real-time updates, PMS integration, order management, and content delivery.
```

## 🔄 Update Repository (Setelah Perubahan)

```bash
# Cek perubahan
git status

# Tambahkan perubahan
git add .

# Commit
git commit -m "Update: [deskripsi perubahan]"

# Push
git push origin main
```

## 🐛 Troubleshooting

### Error: "remote origin already exists"
```bash
# Hapus remote yang lama
git remote remove origin

# Tambahkan remote baru
git remote add origin https://github.com/yourusername/hotel-tv-console.git
```

### Error: "Authentication failed"
1. Setup Personal Access Token di GitHub
2. Atau setup SSH key
3. Atau gunakan GitHub Desktop

### File Sensitif Terlanjur Ter-commit
```bash
# Hapus dari history (HATI-HATI!)
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch path/to/sensitive/file" \
  --prune-empty --tag-name-filter cat -- --all

# Force push (HATI-HATI!)
git push origin --force --all
```

**⚠️ WARNING:** Force push akan mengubah history. Hanya lakukan jika benar-benar perlu!

## 📚 Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [GitHub Desktop](https://desktop.github.com/) - GUI untuk Git

## ✅ Final Checklist

Sebelum membuat repository public:

- [ ] Semua file sensitif sudah di-exclude
- [ ] README.md sudah lengkap dan menarik
- [ ] PORTFOLIO.md sudah dibuat
- [ ] .gitignore sudah benar
- [ ] Code sudah di-review
- [ ] Tidak ada hardcoded credentials
- [ ] Repository description sudah diisi
- [ ] Topics/tags sudah ditambahkan

---

**Selamat!** Proyek Anda sekarang sudah siap untuk dijadikan portfolio di GitHub! 🎉

