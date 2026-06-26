# Deployment Guide

This guide covers deploying the AI Data Automation Platform landing page to various platforms.

## 🌐 Deployment Platforms

### 1. Vercel (Recommended)

Vercel is the creator of Next.js and provides the best Vite integration.

#### Prerequisites
- GitHub account
- Vercel account

#### Steps
1. **Push your code to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/repo.git
   git push -u origin main
   ```

2. **Deploy to Vercel**
   - Visit [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Framework: Select "Vite"
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Click Deploy

3. **Automatic Deployments**
   - Every push to main branch automatically deploys
   - Preview URLs for pull requests

#### Environment Variables (if needed)
1. Go to Project Settings → Environment Variables
2. Add your environment variables
3. They'll be injected during build

### 2. Netlify

Easy drag-and-drop deployment with continuous integration.

#### Prerequisites
- GitHub account
- Netlify account

#### Steps
1. **Build locally first**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify**
   
   **Option A: Git Integration (Recommended)**
   - Push code to GitHub
   - Connect GitHub to Netlify
   - Netlify automatically deploys on push

   **Option B: Manual Deployment**
   ```bash
   npm install -g netlify-cli
   netlify login
   netlify deploy --prod
   ```

3. **netlify.toml Configuration**
   ```toml
   [build]
   command = "npm run build"
   publish = "dist"

   [[redirects]]
   from = "/*"
   to = "/index.html"
   status = 200
   ```

### 3. GitHub Pages

Free hosting directly from GitHub repository.

#### Prerequisites
- GitHub account
- GitHub repository

#### Steps
1. **Update vite.config.js**
   ```javascript
   export default defineConfig({
     base: '/repository-name/', // Change to your repo name
     // ... rest of config
   })
   ```

2. **Create GitHub Actions workflow** (`.github/workflows/deploy.yml`)
   ```yaml
   name: Deploy to GitHub Pages
   
   on:
     push:
       branches:
         - main
   
   jobs:
     build-and-deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v3
         - uses: actions/setup-node@v3
           with:
             node-version: '18'
         - run: npm install
         - run: npm run build
         - uses: peaceiris/actions-gh-pages@v3
           with:
             github_token: ${{ secrets.GITHUB_TOKEN }}
             publish_dir: ./dist
   ```

3. **Enable GitHub Pages**
   - Go to Settings → Pages
   - Set source to "GitHub Actions"

### 4. AWS Amplify

AWS's hosting platform with advanced features.

#### Steps
1. **Amplify Console**
   - Visit AWS Amplify Console
   - Connect GitHub repository
   - Select branch
   - Set build settings:
     - Build command: `npm run build`
     - Output directory: `dist`

2. **Custom Domain**
   - Go to Domain Management
   - Add your custom domain
   - Update DNS records as instructed

### 5. Firebase Hosting

Google's fast, secure, free hosting option.

#### Steps
1. **Initialize Firebase**
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase init hosting
   ```

2. **Configure firebase.json**
   ```json
   {
     "hosting": {
       "public": "dist",
       "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
       "rewrites": [{
         "source": "**",
         "destination": "/index.html"
       }]
     }
   }
   ```

3. **Deploy**
   ```bash
   npm run build
   firebase deploy
   ```

### 6. Self-Hosted (VPS/Dedicated Server)

For complete control over your infrastructure.

#### Steps
1. **Build your project**
   ```bash
   npm run build
   ```

2. **Upload dist folder to server**
   ```bash
   scp -r dist/* user@server:/var/www/html/
   ```

3. **Configure web server (Nginx example)**
   ```nginx
   server {
     listen 80;
     server_name yourdomain.com;

     root /var/www/html;
     index index.html;

     location / {
       try_files $uri /index.html;
     }

     # Gzip compression
     gzip on;
     gzip_types text/plain text/css application/json application/javascript;
   }
   ```

4. **Set up SSL (Let's Encrypt)**
   ```bash
   sudo apt install certbot python3-certbot-nginx
   sudo certbot --nginx -d yourdomain.com
   ```

## 🔐 Security Considerations

### Before Deploying
1. **Environment Variables**
   - Never commit `.env` files
   - Use platform's environment variable settings
   - Keep sensitive data out of code

2. **Headers**
   - Set security headers (CSP, X-Frame-Options, etc.)
   - Use HTTPS only
   - Enable HSTS

3. **CORS**
   - Configure CORS headers properly
   - Only allow trusted origins

### Example Security Headers (Nginx)
```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;
add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;
```

## 📊 Performance Optimization

### Before Deployment
1. **Minification & Compression**
   ```bash
   npm run build
   # Already optimized by Vite
   ```

2. **Image Optimization**
   - Use WebP format
   - Optimize SVGs
   - Use responsive images

3. **Caching Strategy**
   - Static assets: Long-term cache
   - HTML: No cache / short cache
   - CSS/JS: Hash-based caching

### CDN Configuration
For production, use a CDN:
- Cloudflare (Free tier available)
- CloudFront
- Akamai
- Fastly

## 🚀 Deployment Checklist

- [ ] All tests passing
- [ ] Environment variables configured
- [ ] Build successful (`npm run build`)
- [ ] Preview build works (`npm run preview`)
- [ ] SEO meta tags verified
- [ ] Analytics configured
- [ ] Security headers set
- [ ] SSL/HTTPS enabled
- [ ] Custom domain pointing
- [ ] Performance tested
- [ ] Accessibility audit passed
- [ ] Mobile responsiveness verified
- [ ] Backup strategy in place
- [ ] Monitoring/logging configured
- [ ] Team notified

## 📈 Post-Deployment

### Monitoring
1. **Error Tracking**
   - Set up Sentry
   - Configure error alerts

2. **Analytics**
   - Google Analytics setup
   - Custom event tracking

3. **Performance Monitoring**
   - Web Vitals monitoring
   - Lighthouse CI

### Maintenance
1. **Regular Updates**
   ```bash
   npm update
   npm audit fix
   ```

2. **Backup Strategy**
   - Regular automated backups
   - Database snapshots
   - Code repository backups

## 🆘 Troubleshooting

### Common Issues

**Problem: Build fails**
```bash
# Clean install
rm -rf node_modules package-lock.json
npm install
npm run build
```

**Problem: 404 errors after deployment**
- Ensure SPA redirects all routes to index.html
- Check routing configuration

**Problem: Styles not loading**
- Verify CSS paths in production
- Check MIME types are set correctly
- Clear CDN cache

**Problem: Performance issues**
- Check bundle size
- Enable gzip compression
- Use CDN
- Optimize images

## 📞 Support

For issues with specific platforms:
- **Vercel**: vercel.com/support
- **Netlify**: netlify.com/support
- **GitHub Pages**: docs.github.com/pages
- **AWS**: aws.amazon.com/support
- **Firebase**: firebase.google.com/support

## 📚 Additional Resources

- [Vite Deployment Guide](https://vitejs.dev/guide/static-deploy.html)
- [React Production Optimization](https://react.dev/learn/render-and-commit)
- [Web Vitals Guide](https://web.dev/vitals/)
- [SEO Best Practices](https://developers.google.com/search/docs)

---

**Happy Deploying! 🎉**
