# Assets untuk Game CoinHunter

## Struktur Folder
```
Assets/
├── images/
│   ├── BG.png
│   ├── ButtonPlay.png
│   ├── GameOver.png
│   ├── Koin.png
│   ├── Musuh01.png
│   ├── Musuh02.png
│   ├── Musuh03.png
│   ├── PanelCoin.png
│   ├── Tile50.png
│   └── CharaSpriteAnim.png
└── audio/
    ├── koin.mp3
    ├── kalah.mp3
    ├── lompat.mp3
    ├── ganti_level.mp3
    ├── jalan.mp3
    ├── touch.mp3
    └── music_play.mp3
```

## Spesifikasi Assets

### Images

#### 1. **BG.png** (Background)
- Ukuran: 1024x768 pixels
- Format: PNG
- Deskripsi: Background utama game
- Rekomendasi: Gambar landscape dengan tema outdoor/platform game

#### 2. **ButtonPlay.png** (Tombol Play)
- Ukuran: ~200x80 pixels (atau sesuai kebutuhan)
- Format: PNG dengan transparansi
- Deskripsi: Tombol untuk memulai game
- Rekomendasi: Desain tombol yang menarik dengan teks "PLAY"

#### 3. **GameOver.png** (Game Over Screen)
- Ukuran: ~400x200 pixels
- Format: PNG dengan transparansi
- Deskripsi: Gambar yang muncul saat game over
- Rekomendasi: Teks "GAME OVER" dengan desain yang eye-catching

#### 4. **Koin.png** (Koin)
- Ukuran: ~32x32 pixels atau 50x50 pixels
- Format: PNG dengan transparansi
- Deskripsi: Koin yang harus dikumpulkan pemain
- Rekomendasi: Koin emas yang berkilau

#### 5. **Musuh01.png, Musuh02.png, Musuh03.png** (Musuh)
- Ukuran: ~50x50 pixels atau sesuai karakter
- Format: PNG dengan transparansi
- Deskripsi: 3 jenis musuh yang berbeda
- Rekomendasi: Desain monster/musuh yang berbeda untuk variasi

#### 6. **PanelCoin.png** (Panel Coin Counter)
- Ukuran: ~150x60 pixels
- Format: PNG dengan transparansi
- Deskripsi: Panel untuk menampilkan jumlah koin di UI
- Rekomendasi: Panel dengan icon koin kecil

#### 7. **Tile50.png** (Ground/Platform)
- Ukuran: 50x50 pixels
- Format: PNG
- Deskripsi: Tile untuk ground dan platform
- Rekomendasi: Tile yang bisa diulang (tileable) dengan tekstur tanah/rumput

#### 8. **CharaSpriteAnim.png** (Spritesheet Karakter)
- Ukuran Total: 448x93 pixels (10 frames @ 44.8x93 per frame)
- Format: PNG dengan transparansi
- Deskripsi: Spritesheet animasi karakter
- Layout Frame:
  - Frame 0-3: Animasi berjalan ke kiri
  - Frame 4: Pose menghadap depan (idle)
  - Frame 5-8: Animasi berjalan ke kanan
  - Frame 8: Pose lompat kanan
  - Frame 3: Pose lompat kiri

### Audio

#### 1. **koin.mp3**
- Format: MP3
- Durasi: ~0.5-1 detik
- Deskripsi: Sound effect saat mengambil koin
- Rekomendasi: Suara "ting" atau "bling" yang ceria

#### 2. **kalah.mp3**
- Format: MP3
- Durasi: ~1-2 detik
- Deskripsi: Sound effect saat kalah/game over
- Rekomendasi: Suara yang menunjukkan kegagalan

#### 3. **lompat.mp3**
- Format: MP3
- Durasi: ~0.3-0.5 detik
- Deskripsi: Sound effect saat karakter melompat
- Rekomendasi: Suara "hop" atau "jump"

#### 4. **ganti_level.mp3**
- Format: MP3
- Durasi: ~1-2 detik
- Deskripsi: Sound effect saat naik level
- Rekomendasi: Suara fanfare atau achievement

#### 5. **jalan.mp3**
- Format: MP3
- Durasi: ~0.5-1 detik (looping)
- Deskripsi: Sound effect langkah kaki (akan di-loop)
- Rekomendasi: Suara langkah kaki yang bisa diulang dengan smooth

#### 6. **touch.mp3**
- Format: MP3
- Durasi: ~0.3-0.5 detik
- Deskripsi: Sound effect saat menekan tombol
- Rekomendasi: Suara "click" atau "tap"

#### 7. **music_play.mp3**
- Format: MP3
- Durasi: 1-3 menit (looping)
- Deskripsi: Background music saat bermain
- Rekomendasi: Musik upbeat dan ceria yang cocok untuk platform game

## Cara Mendapatkan Assets

### Opsi 1: Membuat Sendiri
- Gunakan software seperti:
  - **Gambar**: Photoshop, GIMP, Aseprite, Piskel
  - **Audio**: Audacity, FL Studio, atau online tools

### Opsi 2: Assets Gratis
- **Gambar**:
  - [OpenGameArt.org](https://opengameart.org/)
  - [Itch.io](https://itch.io/game-assets/free)
  - [Kenney.nl](https://kenney.nl/assets)
  
- **Audio**:
  - [Freesound.org](https://freesound.org/)
  - [OpenGameArt.org](https://opengameart.org/)
  - [Zapsplat.com](https://www.zapsplat.com/)

### Opsi 3: Assets Berbayar
- [Unity Asset Store](https://assetstore.unity.com/)
- [GameDev Market](https://www.gamedevmarket.net/)
- [Envato Market](https://graphicriver.net/)

## Catatan Penting
- Pastikan semua assets memiliki lisensi yang sesuai untuk penggunaan Anda
- Ukuran file sebaiknya dioptimalkan untuk performa web
- Format PNG untuk gambar dengan transparansi
- Format MP3 untuk audio (kompatibel dengan browser)
