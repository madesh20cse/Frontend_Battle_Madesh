# Video Background Setup

## 📹 Autoflow_bg.mp4 Integration

The Hero section now includes support for a video background with the `Autoflow_bg.mp4` file.

## ✅ Setup Instructions

### 1. Add the Video File

Place your `Autoflow_bg.mp4` file in the project root directory's `public` folder:

```
Frontend_Battle/
├── public/
│   └── Autoflow_bg.mp4  ← Place video here
├── src/
├── index.html
└── package.json
```

### 2. Create Public Folder (if it doesn't exist)

```bash
mkdir public
```

### 3. Copy Video File

Copy your `Autoflow_bg.mp4` file to the `public` folder:

```bash
# On Windows
copy Autoflow_bg.mp4 public\Autoflow_bg.mp4

# On Mac/Linux
cp Autoflow_bg.mp4 public/Autoflow_bg.mp4
```

### 4. Verify in vite.config.js

The public folder is automatically served in Vite. No configuration needed!

## 🎥 Video Features

The video background will:
- ✅ Play automatically on page load
- ✅ Loop continuously
- ✅ Be muted (no audio)
- ✅ Work on mobile devices
- ✅ Have a dark overlay for text contrast
- ✅ Play alongside animated gradient overlays

## 📊 Video Recommendations

### File Format
- **Format:** MP4 (H.264)
- **Codec:** H.264 video, AAC audio
- **Resolution:** 1920x1080 or higher
- **Frame Rate:** 30fps or 60fps
- **File Size:** 5-15MB (optimize for web)

### Optimization

```bash
# Using FFmpeg to optimize video
ffmpeg -i input.mp4 -vf scale=1920:1080 -c:v libx264 -crf 23 -c:a aac -b:a 128k Autoflow_bg.mp4
```

### Video Settings (in Hero.jsx)
```jsx
<video
  autoPlay       // Auto-play on load
  loop           // Loop continuously
  muted          // Muted (required for autoplay)
  playsInline    // Play inline on mobile
  className="absolute inset-0 w-full h-full object-cover -z-10"
>
  <source src="/Autoflow_bg.mp4" type="video/mp4" />
</video>
```

## 🎨 Overlay Settings

The video has a semi-transparent dark overlay to ensure content readability:

```jsx
{/* Video Overlay */}
<div className="absolute inset-0 -z-10 bg-dark-900/70"></div>
```

To adjust overlay opacity:
- `bg-dark-900/50` - More transparent (lighter overlay)
- `bg-dark-900/70` - Current (balanced)
- `bg-dark-900/90` - More opaque (darker overlay)

Edit in `src/components/Hero/Hero.jsx` to change.

## 🔧 Troubleshooting

### Video Not Playing
1. ✅ Check file path: Should be in `public/Autoflow_bg.mp4`
2. ✅ Check file format: Must be MP4 (H.264)
3. ✅ Check file size: Shouldn't be too large (< 20MB)
4. ✅ Check browser console: Look for errors

### Video Doesn't Loop
- Ensure `loop` attribute is in the video tag
- Check `Autoflow_bg.mp4` file is valid

### Video Slow to Load
- Optimize video file (reduce resolution/file size)
- Use CDN for video serving in production

### Video Not Showing on Mobile
- Ensure `playsInline` attribute is set
- Check iOS Safari auto-play permissions (requires muted)

## 📱 Mobile Optimization

The video is optimized for mobile with:
- ✅ `playsInline` - Plays in-page instead of fullscreen
- ✅ `muted` - Required for autoplay on mobile
- ✅ `object-cover` - Fills container without distortion
- ✅ Responsive container - Adapts to all screen sizes

## 🚀 Deployment

Video will work on all deployment platforms:
- ✅ Vercel
- ✅ Netlify
- ✅ GitHub Pages
- ✅ AWS Amplify
- ✅ Firebase Hosting
- ✅ Self-hosted

The `public` folder is automatically deployed with your site.

## 🎬 Fallback

If video fails to load, the page will still display correctly with gradient overlays.

## 💡 Advanced: Multiple Formats

For better browser support, you can add multiple formats:

```jsx
<video>
  <source src="/Autoflow_bg.mp4" type="video/mp4" />
  <source src="/Autoflow_bg.webm" type="video/webm" />
  <source src="/Autoflow_bg.ogv" type="video/ogg" />
</video>
```

## 📊 File Size Impact

Typical impact on build size:
- 10MB video: Adds ~10MB to deployment
- Gzipped: Not applicable (binary video file)
- Load time: ~1-2 seconds on 4G

## ✅ Verification

To verify video is working:

1. Start dev server: `npm run dev`
2. Open http://localhost:3000
3. Check Hero section background
4. Look for playing video behind content

## 🎯 Next Steps

1. Place `Autoflow_bg.mp4` in `public/` folder
2. Run `npm run dev`
3. Verify video plays in Hero section
4. Adjust overlay opacity if needed
5. Deploy with `npm run build`

---

For any issues, check:
- Video file exists at `public/Autoflow_bg.mp4`
- Video format is MP4 (H.264)
- Browser developer console for errors
- Network tab to verify video load

Happy filming! 🎬
