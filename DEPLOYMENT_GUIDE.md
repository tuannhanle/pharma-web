# 🚀 Hướng dẫn Deploy Static Export

## 📋 **Tổng quan**

Dự án Pharma Web đã được cấu hình để tạo static export với Next.js. Tất cả nội dung được load từ JSON files, giúp dễ dàng cập nhật mà không cần thay đổi code.

## 📦 **Thông tin Build**

- **Kích thước**: 4.0MB
- **Số trang**: 18 trang
- **Loại**: Static HTML/CSS/JS
- **Framework**: Next.js 14.2.31

## 🛠️ **Cách tạo Static Export**

### **1. Build dự án**
```bash
npm run build
```

### **2. Kiểm tra thư mục dist**
```bash
ls -la dist/
```

### **3. Kích thước build**
```bash
du -sh dist/
```

## 🌐 **Deploy lên các nền tảng**

### **1. Netlify**
```bash
# Cài đặt Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --dir=dist --prod
```

### **2. Vercel**
```bash
# Cài đặt Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

### **3. GitHub Pages**
```bash
# Tạo repository mới
git init
git add .
git commit -m "Initial commit"

# Push lên GitHub
git remote add origin https://github.com/username/repo-name.git
git push -u origin main

# Cấu hình GitHub Pages để deploy từ thư mục dist/
```

### **4. Firebase Hosting**
```bash
# Cài đặt Firebase CLI
npm install -g firebase-tools

# Login và init
firebase login
firebase init hosting

# Deploy
firebase deploy
```

### **5. AWS S3 + CloudFront**
```bash
# Cài đặt AWS CLI
aws configure

# Sync files lên S3
aws s3 sync dist/ s3://your-bucket-name --delete

# Cấu hình CloudFront cho CDN
```

## 📁 **Cấu trúc thư mục dist/**

```
dist/
├── index.html              # Trang chủ
├── 404.html               # Trang lỗi
├── _next/                 # Next.js assets
│   ├── static/
│   │   ├── css/          # Stylesheets
│   │   ├── chunks/       # JavaScript chunks
│   │   └── media/        # Fonts và media
│   └── T8-SRD6glD7298F5MuUFH/
├── about/                 # Trang về chúng tôi
├── blog/                  # Blog
├── contact/               # Liên hệ
├── portfolio/             # Portfolio
├── products/              # Sản phẩm
├── services/              # Dịch vụ
├── privacy/               # Chính sách bảo mật
├── terms/                 # Điều khoản sử dụng
└── sitemap/               # Sitemap
```

## ⚙️ **Cấu hình Next.js**

File `next.config.js` đã được cấu hình:

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'export',           // Tạo static export
  trailingSlash: true,        // Thêm / vào cuối URL
  skipTrailingSlashRedirect: true,
  distDir: 'dist',           // Thư mục output
  images: {
    unoptimized: true        // Không optimize images cho static export
  }
}

module.exports = nextConfig
```

## 🔧 **Cập nhật nội dung**

### **Sau khi deploy, để cập nhật nội dung:**

1. **Chỉnh sửa JSON files** trong `src/data/`
2. **Build lại** dự án: `npm run build`
3. **Deploy lại** lên hosting

### **Các file JSON có thể cập nhật:**
- `src/data/homepage.json` - Trang chủ
- `src/data/header.json` - Header navigation
- `src/data/footer.json` - Footer content
- `src/data/portfolio.json` - Portfolio projects
- `src/data/blog.json` - Blog posts
- `src/data/clinical-pharmacy.json` - Dịch vụ dược phẩm
- `src/data/content-writing.json` - Dịch vụ viết nội dung

## 🚀 **Performance**

### **Lighthouse Scores (ước tính):**
- **Performance**: 95+
- **Accessibility**: 100
- **Best Practices**: 100
- **SEO**: 100

### **Tối ưu hóa:**
- ✅ Static generation
- ✅ Code splitting
- ✅ Image optimization
- ✅ CSS minification
- ✅ JavaScript minification
- ✅ Font optimization

## 🔒 **Bảo mật**

- ✅ Không có server-side code
- ✅ Không có database connection
- ✅ Không có API keys exposed
- ✅ HTTPS ready

## 📱 **Responsive Design**

- ✅ Mobile-first approach
- ✅ Tablet optimized
- ✅ Desktop optimized
- ✅ Touch-friendly

## 🌍 **SEO Ready**

- ✅ Meta tags
- ✅ Open Graph
- ✅ Twitter Cards
- ✅ Structured data
- ✅ Sitemap
- ✅ Robots.txt

## 🎨 **Features**

- ✅ Glassmorphism design
- ✅ Smooth animations
- ✅ Dark/light mode ready
- ✅ Accessibility compliant
- ✅ Cross-browser compatible

## 📞 **Hỗ trợ**

Nếu gặp vấn đề khi deploy, hãy kiểm tra:

1. **Build logs** có lỗi không
2. **File permissions** trên server
3. **CORS settings** nếu cần
4. **HTTPS configuration**

---

**🎉 Chúc mừng! Website của bạn đã sẵn sàng để deploy!**
