# Getting Started with Your 3D Portfolio

## ✅ What's Been Done

Your portfolio has been completely customized with:
- ✅ Your name: Prasidh P Shetty
- ✅ Your title: Web Designer & Full-Stack Developer
- ✅ Your about section and skills
- ✅ Your projects (SLATECORE, ALTUMCV, COMMERCIAX, SIGNALFLOW, macOS Clone, Portfolio Collection)
- ✅ Your social links (GitHub, LinkedIn, Instagram, X, Discord, Telegram, Gmail)
- ✅ Development practices section
- ✅ Footer updated to 2026
- ✅ All meta tags and SEO updated

## 🚀 Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Development Server
```bash
npm run dev
```

The site will open at `http://localhost:5173`

### 3. Build for Production
```bash
npm run build
```

The built files will be in the `dist` folder, ready to deploy.

## 📝 Optional Customizations

### Update the 3D Room Model
If you want to change the 3D room:
1. Create or find a `.glb` 3D model file
2. Replace `public/models/Finale Version 16.glb` with your model
3. Update the path in `Experience/Utils/assets.js` if needed

### Update the Computer Screen Video
The video playing on the computer screen in the 3D scene:
1. Replace `public/textures/kda.mp4` with your video
2. Keep the filename or update it in `Experience/Utils/assets.js`

### Update Social Media Preview Image
When you share your portfolio on social media:
1. Take a screenshot of your portfolio
2. Replace `public/social/screenshot.png` with your screenshot
3. Recommended size: 1200x630px

### Update Favicon
1. Replace `favicon.svg` with your own icon
2. Or create a new one at https://favicon.io/

## 🎨 Customizing Colors

The theme uses CSS variables in `style.css`:

```css
:root{
  /* Light Theme */
  --color-text-light: #333332;
  --color-background-light: #FAF4E5;
  --color-pink-light: #e5a1aa;
  --color-green-light: #7AD0AC;
  --color-blue-light: #8395CD;

  /* Dark Theme */
  --color-text-dark: #FAF4E5;
  --color-background-dark: #8395CD;
}
```

Change these values to customize your color scheme.

## 📱 Testing

### Desktop
- Open in Chrome, Firefox, Safari, Edge
- Test light/dark theme toggle
- Test smooth scrolling
- Check all links work

### Mobile
- Test on actual mobile devices
- Check responsive design
- Test touch scrolling
- Verify all sections are readable

## 🌐 Deployment Options

### Vercel (Recommended)
1. Push your code to GitHub
2. Go to https://vercel.com
3. Import your repository
4. Deploy (it's automatic!)

### Netlify
1. Push your code to GitHub
2. Go to https://netlify.com
3. New site from Git
4. Select your repository
5. Build command: `npm run build`
6. Publish directory: `dist`

### GitHub Pages
1. Run `npm run build`
2. Push the `dist` folder to `gh-pages` branch
3. Enable GitHub Pages in repository settings

## 🐛 Troubleshooting

### Port already in use
```bash
# Kill the process on port 5173
npx kill-port 5173
# Then run again
npm run dev
```

### Dependencies not installing
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### 3D model not loading
- Check the file path in `Experience/Utils/assets.js`
- Ensure the `.glb` file is in `public/models/`
- Check browser console for errors

## 📚 Project Structure

```
portfolio-3d/
├── Experience/              # 3D scene logic
│   ├── Camera.js           # Camera controls
│   ├── Experience.js       # Main experience class
│   ├── Preloader.js        # Loading animations
│   ├── Renderer.js         # WebGL renderer
│   ├── Theme.js            # Light/dark theme
│   ├── Utils/              # Utility functions
│   │   ├── assets.js       # Asset paths
│   │   ├── Resources.js    # Resource loader
│   │   ├── Sizes.js        # Responsive sizing
│   │   └── Time.js         # Animation timing
│   └── World/              # 3D world
│       ├── Controls.js     # Scroll controls
│       ├── Environment.js  # Lighting
│       ├── Floor.js        # Floor circles
│       ├── Room.js         # 3D room model
│       └── World.js        # World manager
├── public/
│   ├── draco/              # 3D compression
│   ├── models/             # 3D models (.glb)
│   ├── social/             # Social images
│   └── textures/           # Videos/textures
├── index.html              # Main HTML ✅ UPDATED
├── main.js                 # Entry point
├── style.css               # Styles
├── package.json            # Dependencies ✅ UPDATED
└── README.md               # Documentation ✅ UPDATED
```

## 🎯 Next Steps

1. **Test locally:** Run `npm run dev` and check everything works
2. **Update images:** Replace screenshot and favicon
3. **Deploy:** Push to GitHub and deploy to Vercel/Netlify
4. **Share:** Update your social media profiles with the new portfolio link!

## 💡 Tips

- The 3D room rotates slightly when you move your mouse
- Scroll down to see smooth animations
- Toggle between light and dark themes
- All sections have scroll-triggered animations
- The site is fully responsive (mobile, tablet, desktop)

## 📞 Need Help?

- Email: shettyprasidh262@gmail.com
- GitHub: https://github.com/Prasidhpshetty7
- Check `CUSTOMIZATION_SUMMARY.md` for detailed changes

---

**Enjoy your new 3D portfolio! 🎉**

Built with ❤️ using Three.js, GSAP, and modern web technologies.
