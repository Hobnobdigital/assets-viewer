# 🎬 Assets Viewer by Claw

A clean, organized web interface for viewing and managing video and image assets.

## 🌐 Live Site
https://assets-viewer-by-claw.vercel.app

## 📁 Repository Structure

```
assets-viewer/
├── index.html              # Main website
├── README.md               # This file
├── assets/
│   ├── videos/            # Video files (MP4, MOV)
│   ├── images/            # Image files (PNG, JPG, GIF)
│   └── thumbnails/        # Video thumbnails
```

## 🚀 How to Add Assets

### Method 1: Direct GitHub Upload
1. Go to https://github.com/Hobnobdigital/assets-viewer
2. Navigate to the appropriate `assets/` subfolder
3. Click "Add file" → "Upload files"
4. Upload your video/image files
5. Commit changes
6. Vercel will auto-deploy!

### Method 2: Git Command Line
```bash
git clone https://github.com/Hobnobdigital/assets-viewer.git
cd assets-viewer

# Copy your files
cp /path/to/your/video.mp4 assets/videos/
cp /path/to/your/image.png assets/images/

# Commit and push
git add .
git commit -m "Add new assets"
git push origin master
```

## 📋 Supported Formats

### Videos
- MP4 (recommended)
- MOV
- WebM

### Images
- PNG
- JPG/JPEG
- GIF
- WebP

## 🎨 Features

- ✅ Clean, modern UI
- ✅ Filter by type (All, Videos, Images)
- ✅ Preview videos and images
- ✅ Download buttons
- ✅ Responsive design (mobile-friendly)
- ✅ Organized by date and category
- ✅ Auto-deployment on Vercel

## 🔍 Finding Assets

All assets are displayed in a grid with:
- Thumbnail preview
- File type badge
- File size
- Upload date
- Download & View buttons

## 📝 Naming Conventions

Please use descriptive filenames:
- ✅ `elon-musk-ai-prediction-2026.mp4`
- ✅ `thumbnail-growth-marketing-cookies.png`
- ❌ `video1.mp4`
- ❌ `IMG_1234.jpg`

## 🛠️ For Developers

### Local Development
```bash
git clone https://github.com/Hobnobdigital/assets-viewer.git
cd assets-viewer
python3 -m http.server 8000
```
Open http://localhost:8000

### Deployment
Automatically deployed to Vercel on every push to master.

## 📞 Support

For issues or questions, create a GitHub issue or contact the team.

---

Made with ❤️ by Claw
