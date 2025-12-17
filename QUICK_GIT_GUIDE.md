# ⚡ Quick Git Guide - Portfolio Upload

## 🎯 Goal
Upload ONLY: `README.md`, `LICENSE`, and `images/` folder to GitHub

## 🚀 Quick Steps

### 1. Initialize Git (if not already done)
```bash
git init
```

### 2. Add ONLY safe files
```bash
git add README.md
git add LICENSE
git add images/
# or
git add screenshots/
```

### 3. Verify (CRITICAL!)
```bash
git status
```
**Must show ONLY:**
- README.md
- LICENSE  
- images/ or screenshots/

**Must NOT show:**
- ❌ Any .php, .py, .js files
- ❌ Any app/, config/, database/ folders

### 4. Commit
```bash
git commit -m "Add portfolio showcase documentation"
```

### 5. Add remote and push
```bash
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

## ⚠️ If you see source code files in `git status`:

**STOP!** Remove them:
```bash
git reset HEAD .
git add README.md LICENSE images/
git status  # Verify again!
```

## 📝 Remember
- `.gitignore` protects NEW files
- Files already tracked need to be manually removed
- Always check `git status` before push!

