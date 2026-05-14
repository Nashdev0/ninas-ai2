# 🎨 Ninas AI Frontend - GitHub Pages

Frontend untuk Ninas AI yang siap deploy ke GitHub Pages.

## 📦 File yang Ada

```
frontend-github/
├── index.html              # File HTML utama
├── assets/                 # Folder assets (CSS & JS)
│   ├── index-*.js         # JavaScript bundle
│   └── index-*.css        # CSS bundle
├── .htaccess              # Config untuk Apache (optional)
└── README.md              # File ini
```

## 🎯 Cara Deploy ke GitHub Pages

### 1️⃣ Buat Repository Baru

1. Buka https://github.com/new
2. Nama repository: `ninasai-frontend` (atau nama lain)
3. **Public** (harus public untuk GitHub Pages gratis)
4. Klik **"Create repository"**

### 2️⃣ Upload File

**Opsi A: Upload Lewat Web (Mudah)**

1. Di repository baru, klik **"uploading an existing file"**
2. Drag & drop semua file dari folder ini:
   - `index.html`
   - Folder `assets/` (semua isinya)
   - `.htaccess` (optional)
3. Klik **"Commit changes"**

**Opsi B: Git Command (Cepat)**

```bash
cd "/media/nashrul/New Volume/backup/penting/project/ninasao/deploy-ready/frontend-github"

git init
git add .
git commit -m "Initial commit: Ninas AI Frontend"
git branch -M main
git remote add origin https://github.com/USERNAME/ninasai-frontend.git
git push -u origin main
```

Ganti `USERNAME` dengan username GitHub kamu!

### 3️⃣ Aktifkan GitHub Pages

1. Di repository, klik **Settings**
2. Scroll ke **"Pages"** (sidebar kiri)
3. Di **"Source"**, pilih **"main"** branch
4. Klik **"Save"**
5. Tunggu 1-2 menit
6. URL website kamu: `https://USERNAME.github.io/ninasai-frontend/`

**Frontend sudah online!** ✅

### 4️⃣ Update API URL

**PENTING!** Setelah backend jalan di Pterodactyl, kamu harus update API URL di frontend.

1. Catat URL backend dari Pterodactyl (contoh: `http://188.166.250.68:2001`)
2. Edit file `assets/index-*.js` di GitHub
3. Cari baris yang ada `const API_URL = "http://localhost:3000";`
4. Ganti dengan URL backend kamu:
   ```javascript
   const API_URL = "http://188.166.250.68:2001";
   ```
5. Commit changes
6. Tunggu 1-2 menit, GitHub Pages auto-update

## 🔄 Cara Update Frontend

Setiap kali ada perubahan:

1. Edit file di GitHub (klik icon pensil)
2. Atau push perubahan lewat git:
   ```bash
   git add .
   git commit -m "Update frontend"
   git push
   ```
3. Tunggu 1-2 menit, GitHub Pages auto-update

## 🎨 Custom Domain (Opsional)

Kalau punya domain sendiri:

1. Di GitHub Settings → Pages
2. Masukkan domain: `ninasai.com`
3. Update DNS domain:
   ```
   Type: CNAME
   Name: @
   Value: USERNAME.github.io
   ```
4. Tunggu propagasi DNS (1-24 jam)
5. Website jadi: `https://ninasai.com` ✅

## 🆘 Troubleshooting

### Website tidak muncul
- Tunggu 1-2 menit setelah push
- Cek Settings → Pages → URL sudah muncul?
- Cek repository harus **Public**

### Error CORS saat connect ke backend
- Pastikan backend sudah update CORS dengan URL GitHub Pages kamu
- Cek di `server.js` backend:
  ```javascript
  app.use(cors({
    origin: ['http://localhost:5173', 'https://USERNAME.github.io'],
    credentials: true
  }));
  ```

### Chat tidak jalan
- Cek API_URL di `assets/index-*.js` sudah benar?
- Cek backend sudah jalan di Pterodactyl?
- Buka Console browser (F12) untuk lihat error

## 💡 Tips

1. **Bookmark URL GitHub Pages** kamu untuk akses cepat
2. **Test di berbagai browser** (Chrome, Firefox, Safari)
3. **Test di mobile** juga untuk memastikan responsive
4. **Backup file** sebelum edit langsung di GitHub

## 🔗 Next Steps

Setelah frontend online:
1. Test buka URL GitHub Pages
2. Test chat dengan AI
3. Test register/login
4. Test semua fitur
5. Share URL ke teman! 🎉

## 📱 Fitur Frontend

- 🏠 Landing page dengan info Ninas AI
- 💬 Chat interface dengan AI
- 👤 Register & Login system
- 🎨 Dark mode support
- 📊 Admin dashboard
- 🔒 Secure authentication
- 📱 Responsive design (mobile-friendly)

---

**Dibuat oleh Nashdev** 🚀
