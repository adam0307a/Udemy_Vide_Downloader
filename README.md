A modern Microsoft Edge , Brave , Chrome , chromium based browser extension for downloading Udemy course videos and transcripts.

![Version](https://img.shields.io/badge/version-3.1.4-blue)
![Edge](https://img.shields.io/badge/browser-Microsoft%20Edge-0078D7)
<img width="1346" height="861" alt="image" src="https://github.com/user-attachments/assets/7c728b4f-8be9-4e84-92e1-17b5c467017c" />

## ✨ Features

### 🎥 Video Download
- Download individual videos with a single click
- Bulk download selected videos simultaneously
- Progress tracking with visual progress bars
- Automatic file organization by instructor and course name
- Sequential download to avoid network overload

### 📝 Transcript Download
- Download video transcripts in SRT format
- **Language selection modal** - Choose from all available subtitle languages per video
- Bulk transcript download for multiple videos in your preferred language
- Automatic language fallback (English if preferred not available)
- Transcripts saved in organized folder structure

### 🎨 Modern UI
- **Dark mode** interface with modern design
- Gradient buttons with smooth hover animations
- Custom scrollbar and input styling
- Responsive layout with clean aesthetics
- Real-time download progress visualization

### ⚙️ Settings
- **Preferred language selection** for transcripts
- Language preferences saved automatically
- Multiple language support (English, Turkish, German, Spanish, French, Italian, Portuguese, Arabic, and more)

## 📦 Installation

### Manual Installation
1. Download or clone this repository
2. Open Microsoft Edge and navigate to `edge://extensions/`
3. Enable **Developer mode** (toggle in the left sidebar or at the bottom)
4. Click **"Load unpacked"**
5. Select the folder containing the extension files
6. The extension icon will appear in your toolbar

### Updating
1. Make changes to the extension files
2. Go to `edge://extensions/`
3. Click the **reload** icon on the Udemy Downloader card

## 🚀 Usage

### Downloading Videos
1. Navigate to any Udemy course page while logged in
2. Click the extension icon in your toolbar
3. Click **"My Courses"** to load your enrolled courses
4. Select a course to view its videos
5. Check the videos you want to download
6. Click **"Download Selected Videos"** button

### Downloading Transcripts
1. In the video list, click the **"Transcript"** button next to any video
2. A language selection modal will appear
3. Choose your preferred language from the list
4. The transcript will download in SRT format

### Bulk Transcript Download
1. Select multiple videos using checkboxes
2. Click **"Download Transcripts"** button
3. Choose the language for all transcripts
4. Wait for the download process to complete
5. A summary will show success/failed downloads

### Settings
1. Click **Settings** in the left sidebar
2. Select your preferred transcript language
3. Click **Save Settings** to store your preference

## 📁 Download Structure

Videos and transcripts are automatically organized:

```
Udemy Download/
├── Instructor Name/
    └── Course Name/
        ├── 1. Introduction.mp4
        ├── 2. Getting Started.mp4
        ├── Transcripts/
        │   ├── 1. Introduction.srt
        │   └── 2. Getting Started.srt
```

## 🛠️ Technical Details

### Manifest Version
- Manifest V2

### Permissions
- `*://*.udemy.com/*` - Access Udemy API
- `*://*.udemycdn.com/*` - Access CDN for transcripts
- `downloads` - Download videos and files
- `downloads.shelf` - Manage download shelf
- `cookies` - Authentication with Udemy
- `storage` - Save user preferences

### Dependencies
- jQuery 3.5.1
- DataTables 1.10.21
- Bootstrap 4.4.1

### Architecture
- **background.js** - Main application logic and API calls
- **createWindow.js** - Window management
- **popup.html** - User interface
- **custom.css** - Styling and theming

## ⚠️ Requirements

- Microsoft Edge browser
- Active Udemy account with enrolled courses
- Internet connection
- Sufficient disk space for video downloads

## 🐛 Known Limitations

- Only downloads video assets (not quizzes, articles, or files)
- Requires active Udemy login
- Some courses may not have transcripts available
- Download speed depends on your internet connection

## 🔧 Troubleshooting

### Extension not working?
1. Make sure you're logged into Udemy
2. Reload the extension from `edge://extensions/`
3. Clear browser cache and cookies
4. Check console for errors (F12)

### Transcripts not downloading?
1. Check if the video has captions/transcripts available
2. Try a different language
3. Check browser console for CORS errors

### Videos not downloading?
1. Check download permissions in Edge settings
2. Ensure "Ask where to save each file" is disabled for automatic downloads
3. Check available disk space

## 📄 License

This project is for educational purposes only. Please respect Udemy's Terms of Service and copyright policies.

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## ⚠️ Disclaimer

This extension is not affiliated with or endorsed by Udemy. Use at your own risk and in compliance with applicable laws and Udemy's Terms of Service.
