# 🎮 START HERE - Panduan Assets CoinHunter

Selamat datang! File ini adalah panduan utama untuk mendapatkan semua assets yang dibutuhkan game CoinHunter Anda.

---

## 📋 Quick Overview

Game CoinHunter membutuhkan:
- **10 file gambar** (PNG)
- **7 file audio** (MP3)

**Total: 17 files**

---

## 🚀 Pilih Jalur Anda

### 🏃 Jalur 1: CEPAT (Untuk Testing) - 15 menit
**Cocok untuk**: Ingin cepat test game, tidak peduli kualitas visual

1. **Buka file**: `asset-generator.html` di browser
2. **Download semua gambar** (10 files) dengan klik tombol download
3. **Simpan ke**: `Assets/images/`
4. **Download audio** dari link cepat di bawah
5. **Simpan ke**: `Assets/audio/`
6. ✅ **Test game!**

**Link Audio Cepat** (gunakan SFXR):
- Buka: https://sfxr.me/
- Generate 7 sound effects
- Download dan rename sesuai kebutuhan

---

### 🎨 Jalur 2: KUALITAS (Untuk Game Bagus) - 1-2 jam
**Cocok untuk**: Ingin game terlihat profesional

1. **Baca**: `FREE_ASSETS_SOURCES.md` untuk daftar sumber
2. **Download dari Kenney.nl** (Rekomendasi terbaik):
   - Character: https://kenney.nl/assets/platformer-characters-1
   - Tiles & Objects: https://kenney.nl/assets/platformer-pack-redux
   - UI: https://kenney.nl/assets/ui-pack
3. **Download audio dari Freesound.org**:
   - Baca panduan di: `AUDIO_GUIDE.md`
4. **Edit & rename** sesuai kebutuhan
5. **Simpan ke folder yang sesuai**
6. ✅ **Test game!**

---

### 🎯 Jalur 3: CUSTOM (Buat Sendiri) - Beberapa hari
**Cocok untuk**: Ingin game yang unik dan original

1. **Baca**: `FREE_ASSETS_SOURCES.md` bagian "Tools"
2. **Untuk Gambar**: Gunakan Piskel atau Aseprite
3. **Untuk Audio**: Gunakan BFXR + Audacity
4. **Untuk Music**: Gunakan BeepBox atau LMMS
5. **Follow spesifikasi** di `README.md`
6. ✅ **Test game!**

---

## 📁 Struktur Folder yang Benar

Pastikan struktur folder Anda seperti ini:

```
CoinHunter/
├── index.html
├── scenePlay.js
├── tes.js
└── Assets/
    ├── 📄 START_HERE.md (file ini)
    ├── 📄 README.md
    ├── 📄 CHECKLIST.md
    ├── 📄 AUDIO_GUIDE.md
    ├── 📄 FREE_ASSETS_SOURCES.md
    ├── 📄 asset-generator.html
    │
    ├── 📁 images/
    │   ├── BG.png ⬅️ Harus ada!
    │   ├── ButtonPlay.png ⬅️ Harus ada!
    │   ├── GameOver.png ⬅️ Harus ada!
    │   ├── Koin.png ⬅️ Harus ada!
    │   ├── Musuh01.png ⬅️ Harus ada!
    │   ├── Musuh02.png ⬅️ Harus ada!
    │   ├── Musuh03.png ⬅️ Harus ada!
    │   ├── PanelCoin.png ⬅️ Harus ada!
    │   ├── Tile50.png ⬅️ Harus ada!
    │   └── CharaSpriteAnim.png ⬅️ Harus ada!
    │
    └── 📁 audio/
        ├── koin.mp3 ⬅️ Harus ada!
        ├── kalah.mp3 ⬅️ Harus ada!
        ├── lompat.mp3 ⬅️ Harus ada!
        ├── ganti_level.mp3 ⬅️ Harus ada!
        ├── jalan.mp3 ⬅️ Harus ada!
        ├── touch.mp3 ⬅️ Harus ada!
        └── music_play.mp3 ⬅️ Harus ada!
```

---

## ✅ Checklist Cepat

Gunakan checklist ini untuk tracking progress:

### Images (10 files):
- [ ] BG.png
- [ ] ButtonPlay.png
- [ ] GameOver.png
- [ ] Koin.png
- [ ] Musuh01.png
- [ ] Musuh02.png
- [ ] Musuh03.png
- [ ] PanelCoin.png
- [ ] Tile50.png
- [ ] CharaSpriteAnim.png

### Audio (7 files):
- [ ] koin.mp3
- [ ] kalah.mp3
- [ ] lompat.mp3
- [ ] ganti_level.mp3
- [ ] jalan.mp3
- [ ] touch.mp3
- [ ] music_play.mp3

**Progress: [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] (0/17)**

---

## 🎯 Langkah-langkah Detail

### Step 1: Persiapan
1. Buka folder `Assets/images/` dan `Assets/audio/`
2. Pastikan folder kosong dan siap diisi

### Step 2: Dapatkan Gambar
**Opsi A - Cepat (Placeholder):**
1. Buka `asset-generator.html` di browser (double-click file)
2. Scroll ke bawah, klik semua tombol "Download"
3. Simpan semua file ke `Assets/images/`

**Opsi B - Kualitas (Download):**
1. Buka https://kenney.nl/assets
2. Download pack yang relevan
3. Extract dan pilih gambar yang cocok
4. Rename sesuai kebutuhan (lihat README.md)
5. Simpan ke `Assets/images/`

### Step 3: Dapatkan Audio
**Opsi A - Cepat (Generate):**
1. Buka https://sfxr.me/
2. Klik "Pickup/Coin" → Download → Rename jadi `koin.mp3`
3. Klik "Jump" → Download → Rename jadi `lompat.mp3`
4. Klik "Hit/Hurt" → Download → Rename jadi `kalah.mp3`
5. Klik "Powerup" → Download → Rename jadi `ganti_level.mp3`
6. Klik "Blip/Select" → Download → Rename jadi `touch.mp3`
7. Untuk `jalan.mp3` dan `music_play.mp3`, download dari Freesound.org

**Opsi B - Kualitas (Download):**
1. Buka https://freesound.org/ (buat akun gratis)
2. Search setiap sound yang dibutuhkan
3. Download dan rename sesuai kebutuhan
4. Simpan ke `Assets/audio/`

### Step 4: Verifikasi
1. Buka `CHECKLIST.md`
2. Centang setiap file yang sudah ada
3. Pastikan nama file **persis sama** (case-sensitive!)
4. Pastikan format benar (PNG untuk gambar, MP3 untuk audio)

### Step 5: Test Game
1. Buka `index.html` di browser (Chrome/Firefox recommended)
2. Tekan F12 untuk buka Console
3. Klik tombol Play
4. Test semua fitur:
   - ✅ Background muncul
   - ✅ Karakter bisa bergerak (Arrow keys / WASD)
   - ✅ Karakter bisa lompat (Space / W / Up)
   - ✅ Koin bisa diambil
   - ✅ Sound effects terdengar
   - ✅ Music playing
   - ✅ Level transition works
   - ✅ Enemy muncul di level 3+
   - ✅ Game over saat kena musuh

### Step 6: Troubleshooting
Jika ada masalah, cek:
1. **Console browser** (F12) untuk error messages
2. **Nama file** - harus persis sama dengan di code
3. **Path folder** - harus di `Assets/images/` dan `Assets/audio/`
4. **Format file** - PNG untuk gambar, MP3 untuk audio
5. **Case sensitivity** - `Koin.png` ≠ `koin.png`

---

## 📚 File Panduan Lainnya

Setelah membaca file ini, Anda bisa baca file-file berikut untuk detail lebih lanjut:

1. **README.md** - Spesifikasi lengkap setiap asset
2. **CHECKLIST.md** - Checklist detail dengan progress tracker
3. **AUDIO_GUIDE.md** - Panduan lengkap untuk audio
4. **FREE_ASSETS_SOURCES.md** - Daftar lengkap sumber assets gratis
5. **asset-generator.html** - Tool untuk generate placeholder images

---

## 🆘 Butuh Bantuan?

### Error: "Failed to load resource"
**Solusi**:
- Cek nama file (harus persis sama)
- Cek path folder (harus di `Assets/images/` atau `Assets/audio/`)
- Cek format file (PNG atau MP3)

### Error: "Cannot read property of undefined"
**Solusi**:
- Pastikan semua file ada
- Refresh browser (Ctrl+F5)
- Clear cache browser

### Gambar tidak muncul
**Solusi**:
- Cek ukuran file (jangan terlalu besar, max 1MB per file)
- Cek format (harus PNG)
- Cek transparansi (gunakan PNG-24 jika perlu transparansi)

### Audio tidak terdengar
**Solusi**:
- Cek volume browser dan sistem
- Cek format (harus MP3)
- Cek console untuk error
- Test di browser lain (Chrome recommended)

---

## 💡 Tips Pro

1. **Backup**: Simpan copy assets di tempat lain
2. **Organize**: Buat subfolder jika assets banyak
3. **Optimize**: Compress gambar dengan TinyPNG.com
4. **Consistent**: Gunakan style yang konsisten untuk semua assets
5. **Test Early**: Test setiap asset sebelum lanjut ke yang lain
6. **Version Control**: Gunakan Git untuk track changes
7. **Document**: Catat sumber assets untuk atribusi

---

## 🎉 Setelah Selesai

Setelah semua assets terpasang dan game berjalan:

1. ✅ **Celebrate!** - Game Anda sudah jalan!
2. 📝 **Buat CREDITS.txt** - Cantumkan atribusi jika perlu
3. 🎨 **Polish** - Ganti placeholder dengan assets lebih bagus
4. 🐛 **Debug** - Fix bugs yang ditemukan
5. 🚀 **Deploy** - Upload ke itch.io atau GitHub Pages
6. 📢 **Share** - Bagikan ke teman dan komunitas!

---

## 🔗 Quick Links

- **Kenney Assets**: https://kenney.nl/assets
- **Freesound**: https://freesound.org/
- **OpenGameArt**: https://opengameart.org/
- **SFXR**: https://sfxr.me/
- **BeepBox**: https://www.beepbox.co/
- **Piskel**: https://www.piskelapp.com/
- **TinyPNG**: https://tinypng.com/

---

## 📊 Estimasi Waktu

| Jalur | Waktu | Kualitas | Kesulitan |
|-------|-------|----------|-----------|
| Jalur 1: Cepat | 15 menit | ⭐⭐ | Mudah |
| Jalur 2: Kualitas | 1-2 jam | ⭐⭐⭐⭐ | Sedang |
| Jalur 3: Custom | Beberapa hari | ⭐⭐⭐⭐⭐ | Sulit |

---

## ✨ Motivasi

> "The secret to getting ahead is getting started." - Mark Twain

Jangan overthink! Mulai dengan placeholder dulu, polish nanti. Yang penting game jalan dan fun to play! 🎮

---

**Good luck dan selamat berkarya! 🚀**

Jika ada pertanyaan, cek file-file panduan lainnya atau search di Google/YouTube.

---

*Last updated: 2026*
*Game: CoinHunter - Phaser 3 Platform Game*
