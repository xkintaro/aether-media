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
     A fast batch tool for converting, compressing and resizing media files.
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
    <a href="#warning">Warning</a> •
    <a href="#about">About</a> •
    <a href="#features">Features</a> •
    <a href="#tech">Tech</a> •
    <a href="#setup">Setup</a> •
    <a href="#gallery">Gallery</a> •
    <a href="#license">License</a>
  </p>

  <br />
  <br />
</div>

## <a id="warning"></a> ⚠️ Warning

> I wrote this documentation for version 1.0.0 of the project. I have changed the quality adjustment logic, fixed many bugs, and added many useful new features. However, I haven't had time to write new documentation yet. Actually, there isn't much technical information or critical instructions in the documentation that you would desperately need anyway. You can easily understand how it works as soon as you run the program.
>
> Date this Warning was Written: May 08, 2026

## <a id="about"></a> 📋 About

**Aether Media** is a desktop tool that converts, compresses, resizes and renames video, audio and image files in batches, quickly and easily.

It is built on the performance of **Rust** and the lightweight **Tauri** framework. **FFmpeg** handles video and audio processing, and **ImageMagick** handles image conversion, resizing and thumbnails. Your files are never uploaded to a server, every process runs locally on your own device.

## <a id="features"></a> ✨ Features

- **Format support**: Convert videos to MP4, MKV, MOV or WEBM, audio to MP3, AAC, M4A or OGG, and images to JPG, PNG or WEBP.
- **Quality control**: Set the quality between 0% and 100%. For videos the CRF value is calculated automatically to balance size and quality.
- **Audio extraction**: Extract only the audio stream of a video as MP3, WAV or AAC.
- **Batch queue**: Add many files at once and process them one after another, or drop them anywhere on the window.
- **Resizing**: Resize images and videos with Fit, Cover or Stretch modes, and fill the gaps with a black, white or transparent background. Transparent works for PNG and WebM.
- **File naming**: Build output names from a prefix, date and time, random characters or the original name, and clean invalid characters and spaces.
- **Per-file settings**: Change the conversion settings of each file in the queue separately.
- **Progress tracking**: Follow the status and progress bar of every file and read detailed error messages.
- **Process control**: Pause, resume or cancel running conversions.
- **Session recovery**: Your queue and settings are restored after an unexpected close, so you can continue where you left off.
- **Bulk selection**: Select files with `Ctrl + Click` and `Ctrl + A`, just like in Windows Explorer.
- **Error handling**: Re-queue or clear failed files with a single click.
- **Dark interface**: A modern dark theme that is easy on the eyes.

## <a id="tech"></a> 🛠️ Tech

### Frontend

- `React`: user interface
- `TypeScript`: type-safe code
- `Vite`: development server and build
- `Tailwind CSS`: styling
- `Radix UI`: accessible interface components
- `Zustand`: global state management
- `Immer`: immutable state updates
- `Framer Motion`: animations and transitions
- `TanStack Virtual`: smooth scrolling in long file lists
- `Lucide React`: icons

### Backend

- `Rust`: native processing logic
- `Tauri`: desktop application framework
- `Tokio`: asynchronous process handling
- `FFmpeg`: video and audio conversion
- `ImageMagick`: image conversion, resizing and thumbnails

## <a id="setup"></a> 🚀 Setup

### Requirements

- **Node.js 18 or newer**
- **Rust**: latest stable version
- **FFmpeg** and **ImageMagick**: both engines must be placed under `src-tauri/binaries`, see step 3

### Step-by-Step Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/xkintaro/aether-media.git
   cd aether-media
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set up the media engines for Windows x64**

   - Create the `src-tauri/binaries` directory if it does not exist. Both engines are required by the Tauri configuration for development and builds.
   - **FFmpeg**: Download a Windows x64 GPL **static** build from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases). Extract `ffmpeg.exe` and rename it to `ffmpeg-x86_64-pc-windows-msvc.exe`.
   - **ImageMagick**: Download a Windows x64 **portable static** archive, such as `portable-Q16-x64.7z`, from the [official download page](https://imagemagick.org/download/). Extract it, rename `magick.exe` to `magick-x86_64-pc-windows-msvc.exe`, and keep the archive's supporting configuration files alongside it.
   - Place the executables at these exact paths, because Tauri requires the target suffix:

     ```text
     src-tauri/binaries/ffmpeg-x86_64-pc-windows-msvc.exe
     src-tauri/binaries/magick-x86_64-pc-windows-msvc.exe
     ```

   - Verify both engines from the project root in PowerShell:

     ```powershell
     .\src-tauri\binaries\ffmpeg-x86_64-pc-windows-msvc.exe -version
     .\src-tauri\binaries\magick-x86_64-pc-windows-msvc.exe -version
     ```

   - Engine binaries are ignored by Git and must be downloaded separately after cloning.

4. **Start the application**

   ```bash
   npm run tauri dev
   ```

### Build

To create a distributable `.exe` installer for the application:

```bash
npm run tauri build
```

The output files are created in the `src-tauri/target/release/bundle/nsis` directory.

## <a id="structure"></a> 📂 Project Structure

```
aether-media/
├── src/                        # Frontend, React and TypeScript
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   ├── store/
│   └── types/
├── src-tauri/                  # Backend, Rust and Tauri
│   ├── src/
│   │   ├── modules/
│   │   │   ├── ffmpeg.rs       # FFmpeg command generator
│   │   │   ├── imagemagick.rs  # ImageMagick command generator
│   │   │   ├── naming.rs       # File naming logic
│   │   │   └── thumbnail.rs    # Thumbnail generation
│   │   ├── commands.rs
│   │   ├── error.rs
│   │   ├── state.rs
│   │   └── types.rs
│   ├── binaries/               # FFmpeg and ImageMagick, not included in the repo
│   │   ├── ffmpeg-x86_64-pc-windows-msvc.exe
│   │   └── magick-x86_64-pc-windows-msvc.exe
│   └── tauri.conf.json
└── public/
```

## <a id="gallery"></a> 🖼️ Gallery

<img src="readme-assets/gallery/01.jpg" width="100%" />

<img src="readme-assets/gallery/02.jpg" width="100%" />

<img src="readme-assets/gallery/03.jpg" width="100%" />

<img src="readme-assets/gallery/04.jpg" width="100%" />

## <a id="license"></a> 📄 License

This project is licensed under the **GNU General Public License v3.0**. See the [LICENSE](LICENSE) file for details.

This project includes **FFmpeg**, which is also distributed under GPL v3. For more information, visit [ffmpeg.org/legal.html](https://ffmpeg.org/legal.html).

#

<p align="center">
  <sub>❤️ Mustafa TAŞAL (kintaro)</sub>
</p>
