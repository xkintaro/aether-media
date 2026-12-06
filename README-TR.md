<a href="README.md">
  <img src="https://img.shields.io/badge/Language-English-blue?style=flat-square&logo=google-translate&logoColor=white" alt="English">
</a>
<a href="README-TR.md">
  <img src="https://img.shields.io/badge/Language-Türkçe-red?style=flat-square&logo=google-translate&logoColor=white" alt="Türkçe">
</a>

  <br />
  <br />

<div align="center">
  <img src="readme-assets/readme-logo.png" width="120" height="120" />
  <br />
  <br />

  <p>
     Medya dosyalarını dönüştüren, sıkıştıran ve boyutlandıran hızlı toplu işleme aracı.
  </p>

![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-FFC131?style=for-the-badge&logo=tauri&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)
![ImageMagick](https://img.shields.io/badge/ImageMagick-990000?style=for-the-badge&logoColor=white)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)

  <p>
    <a href="#warning">Uyarı</a> •
    <a href="#about">Hakkında</a> •
    <a href="#features">Özellikler</a> •
    <a href="#tech">Teknolojiler</a> •
    <a href="#setup">Kurulum</a> •
    <a href="#gallery">Galeri</a> •
    <a href="#license">Lisans</a>
  </p>

  <br />
  <br />
</div>

## <a id="warning"></a> ⚠️ Uyarı

> Bu dokümanı projenin 1.0.0 sürümü için yazmıştım. Kalite ayarlama mantığını değiştirdim, birçok hatayı giderdim ve çok yararlı yeni özellikler ekledim. Ancak yeni bir doküman yazmaya vaktim olmadı. Aslında dokümanda zaten fazla teknik bilgi ya da çok ihtiyaç duyacağınız bir yönerge yok. Programı çalıştırır çalıştırmaz neyin ne olduğunu kolayca anlayabilirsiniz.
>
> Bu Uyarıyı Yazdığım Tarih: 08 Mayıs 2026

## <a id="about"></a> 📋 Hakkında

**Aether Media**, video, ses ve görsel dosyalarını toplu olarak hızlı ve kolay bir şekilde dönüştüren, sıkıştıran, boyutlandıran ve yeniden adlandıran bir masaüstü aracıdır.

**Rust** dilinin performansı ve hafif **Tauri** çatısı üzerine inşa edilmiştir. Video ve ses işlemlerini **FFmpeg**, görsel dönüştürme, boyutlandırma ve küçük resim oluşturmayı **ImageMagick** yapar. Dosyalarınız asla bir sunucuya yüklenmez, tüm işlemler kendi cihazınızda yerel olarak gerçekleşir.

## <a id="features"></a> ✨ Özellikler

- **Format desteği**: Videoları MP4, MKV, MOV veya WEBM, sesleri MP3, AAC, M4A veya OGG, görselleri JPG, PNG veya WEBP formatına dönüştürün.
- **Kalite kontrolü**: Kaliteyi %0 ile %100 arasında ayarlayın. Videolarda boyut ve kalite dengesi için CRF değeri otomatik hesaplanır.
- **Ses ayıklama**: Bir videonun yalnızca ses akışını MP3, WAV veya AAC olarak ayıklayın.
- **Toplu kuyruk**: Aynı anda birçok dosya ekleyip sırayla işleyin ya da dosyaları pencerenin herhangi bir yerine bırakın.
- **Boyutlandırma**: Görselleri ve videoları Fit, Cover veya Stretch modlarıyla boyutlandırın, boşlukları siyah, beyaz veya şeffaf arka planla doldurun. Şeffaf arka plan PNG ve WebM için çalışır.
- **Dosya adlandırma**: Çıktı adlarını önek, tarih ve saat, rastgele karakterler veya özgün adla oluşturun, geçersiz karakterleri ve boşlukları temizleyin.
- **Dosya başına ayar**: Kuyruktaki her dosyanın dönüştürme ayarlarını ayrı ayrı değiştirin.
- **İlerleme takibi**: Her dosyanın durumunu ve ilerleme çubuğunu izleyin, ayrıntılı hata mesajlarını okuyun.
- **İşlem kontrolü**: Devam eden dönüştürmeleri duraklatın, sürdürün veya iptal edin.
- **Oturum kurtarma**: Uygulama beklenmedik şekilde kapansa bile kuyruğunuz ve ayarlarınız geri yüklenir, kaldığınız yerden devam edebilirsiniz.
- **Toplu seçim**: Windows Gezgini'ndeki gibi `Ctrl + Tık` ve `Ctrl + A` ile dosyaları seçin.
- **Hata yönetimi**: Başarısız dosyaları tek tıkla yeniden kuyruğa alın veya temizleyin.
- **Karanlık arayüz**: Göz yormayan modern bir karanlık tema.

## <a id="tech"></a> 🛠️ Teknolojiler

### Frontend

- `React`: kullanıcı arayüzü
- `TypeScript`: tür güvenli kod
- `Vite`: geliştirme sunucusu ve derleme
- `Tailwind CSS`: stil
- `Radix UI`: erişilebilir arayüz bileşenleri
- `Zustand`: genel durum yönetimi
- `Immer`: değişmez durum güncellemeleri
- `Framer Motion`: animasyonlar ve geçişler
- `TanStack Virtual`: uzun dosya listelerinde akıcı kaydırma
- `Lucide React`: simgeler

### Backend

- `Rust`: yerel işleme mantığı
- `Tauri`: masaüstü uygulama çatısı
- `Tokio`: eşzamansız işlem yönetimi
- `FFmpeg`: video ve ses dönüştürme
- `ImageMagick`: görsel dönüştürme, boyutlandırma ve küçük resimler

## <a id="setup"></a> 🚀 Kurulum

### Gereksinimler

- **Node.js 18 veya üzeri**
- **Rust**: en son kararlı sürüm
- **FFmpeg** ve **ImageMagick**: iki motor da `src-tauri/binaries` altına yerleştirilmelidir, 3. adıma bakın

### Adım Adım Kurulum

1. **Depoyu klonlayın**

   ```bash
   git clone https://github.com/xkintaro/aether-media.git
   cd aether-media
   ```

2. **Bağımlılıkları yükleyin**

   ```bash
   npm install
   ```

3. **Windows x64 için medya motorlarını hazırlayın**

   - `src-tauri/binaries` dizini yoksa oluşturun. Tauri yapılandırması, geliştirme ve derleme için iki motoru da gerektirir.
   - **FFmpeg**: [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases) adresinden Windows x64 için GPL lisanslı **statik** bir derleme indirin. `ffmpeg.exe` dosyasını çıkarıp adını `ffmpeg-x86_64-pc-windows-msvc.exe` yapın.
   - **ImageMagick**: [Resmî indirme sayfasından](https://imagemagick.org/download/) Windows x64 için `portable-Q16-x64.7z` gibi **taşınabilir statik** bir arşiv indirin. Arşivi çıkarın, `magick.exe` dosyasının adını `magick-x86_64-pc-windows-msvc.exe` yapın ve arşivdeki yardımcı yapılandırma dosyalarını yanında tutun.
   - Çalıştırılabilir dosyaları aşağıdaki tam yollara yerleştirin, çünkü Tauri hedef platform son ekini gerektirir:

     ```text
     src-tauri/binaries/ffmpeg-x86_64-pc-windows-msvc.exe
     src-tauri/binaries/magick-x86_64-pc-windows-msvc.exe
     ```

   - Proje kök dizininde PowerShell ile iki motoru da doğrulayın:

     ```powershell
     .\src-tauri\binaries\ffmpeg-x86_64-pc-windows-msvc.exe -version
     .\src-tauri\binaries\magick-x86_64-pc-windows-msvc.exe -version
     ```

   - Motor dosyaları Git tarafından yok sayılır, depoyu klonladıktan sonra ayrıca indirilmelidir.

4. **Uygulamayı başlatın**

   ```bash
   npm run tauri dev
   ```

### Derleme

Uygulama için dağıtılabilir bir `.exe` yükleyicisi oluşturmak için:

```bash
npm run tauri build
```

Çıktı dosyaları `src-tauri/target/release/bundle/nsis` dizininde oluşturulur.

## <a id="structure"></a> 📂 Proje Yapısı

```
aether-media/
├── src/                        # Frontend, React ve TypeScript
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   ├── store/
│   └── types/
├── src-tauri/                  # Backend, Rust ve Tauri
│   ├── src/
│   │   ├── modules/
│   │   │   ├── ffmpeg.rs       # FFmpeg komut oluşturucu
│   │   │   ├── imagemagick.rs  # ImageMagick komut oluşturucu
│   │   │   ├── naming.rs       # Dosya adlandırma mantığı
│   │   │   └── thumbnail.rs    # Küçük resim oluşturma
│   │   ├── commands.rs
│   │   ├── error.rs
│   │   ├── state.rs
│   │   └── types.rs
│   ├── binaries/               # FFmpeg ve ImageMagick, depoya dahil değil
│   │   ├── ffmpeg-x86_64-pc-windows-msvc.exe
│   │   └── magick-x86_64-pc-windows-msvc.exe
│   └── tauri.conf.json
└── public/
```

## <a id="gallery"></a> 🖼️ Galeri

<img src="readme-assets/gallery/01.jpg" width="100%" />

<img src="readme-assets/gallery/02.jpg" width="100%" />

<img src="readme-assets/gallery/03.jpg" width="100%" />

<img src="readme-assets/gallery/04.jpg" width="100%" />

## <a id="license"></a> 📄 Lisans

Bu proje **GNU General Public License v3.0** kapsamında lisanslanmıştır. Detaylar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.

Bu proje, yine GPL v3 kapsamında dağıtılan **FFmpeg**'i barındırır. Daha fazla bilgi için [ffmpeg.org/legal.html](https://ffmpeg.org/legal.html) adresini ziyaret edin.

#

<p align="center">
  <sub>❤️ Mustafa TAŞAL (kintaro)</sub>
</p>
