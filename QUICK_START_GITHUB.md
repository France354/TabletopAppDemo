# 🚀 Quick Start: Upload to GitHub

## Fastest Method (5 Minutes)

### Method 1: GitHub Desktop (Recommended for Beginners)

1. **Download GitHub Desktop**
   - Go to: https://desktop.github.com/
   - Install and sign in

2. **Create Repository**
   - File → New Repository
   - Name: `restaurant-promo-app`
   - Click "Create Repository"

3. **Add Files**
   - Copy all your files into the repository folder
   - GitHub Desktop will detect them automatically

4. **Publish**
   - Write commit message: "Initial commit - Complete MVP"
   - Click "Commit to main"
   - Click "Publish repository"
   - Choose Public/Private
   - Click "Publish"

✅ **Done!** Repository is live at: https://github.com/YOUR_USERNAME/restaurant-promo-app

---

### Method 2: Command Line (For Developers)

```bash
# 1. Navigate to your project folder
cd restaurant-promo-app

# 2. Initialize git
git init

# 3. Add all files
git add .

# 4. Commit
git commit -m "Initial commit - Complete MVP"

# 5. Create repository on GitHub (https://github.com/new)
#    Name: restaurant-promo-app

# 6. Add remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/restaurant-promo-app.git

# 7. Push to GitHub
git branch -M main
git push -u origin main
```

✅ **Done!** Check: https://github.com/YOUR_USERNAME/restaurant-promo-app

---

## 🔒 Security Checklist

Before uploading, verify:
- [ ] No `.env` file (only `.env.example`)
- [ ] No `node_modules/` folder
- [ ] No API keys or passwords in code
- [ ] `.gitignore` file is present

---

## 📁 Files to Upload

Make sure you have:
```
restaurant-promo-app/
├── backend/              ✅
├── docs/                 ✅
├── README.md             ✅
├── LICENSE               ✅
├── .gitignore            ✅
├── .env.example          ✅
├── CONTRIBUTING.md       ✅
└── GITHUB_GUIDE.md       ✅
```

---

## 🆘 Troubleshooting

**Can't find files?**
- All files are in `/mnt/user-data/outputs/restaurant-promo-app/`

**Git not installed?**
- Download: https://git-scm.com/downloads

**GitHub account?**
- Sign up: https://github.com/signup

**Large files error?**
- Make sure `node_modules/` is in `.gitignore`
- Don't commit `logs/` or database files

---

## 📝 After Upload

1. **Add Topics** (on GitHub)
   - `restaurant`, `loyalty`, `sms`, `nodejs`, `postgresql`

2. **Share URL**
   - https://github.com/YOUR_USERNAME/restaurant-promo-app

3. **Next Steps**
   - Deploy to Heroku (see SETUP_GUIDE.md)
   - Add screenshots
   - Invite collaborators

---

## 🎯 Your Repository URL

After creation, share:
```
https://github.com/YOUR_USERNAME/restaurant-promo-app
```

Clone command for others:
```bash
git clone https://github.com/YOUR_USERNAME/restaurant-promo-app.git
```

---

**Need detailed help? See GITHUB_GUIDE.md**
