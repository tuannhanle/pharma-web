# 🚀 Hướng dẫn Deploy lên GitHub Pages

## 📋 **Tổng quan**

GitHub Pages là dịch vụ hosting miễn phí cho static websites. Dự án này đã được cấu hình để tự động deploy lên GitHub Pages thông qua GitHub Actions.

## 🎯 **Lợi ích của GitHub Pages**

✅ **Miễn phí hoàn toàn**  
✅ **Tự động deploy** qua GitHub Actions  
✅ **HTTPS tự động**  
✅ **Custom domain** hỗ trợ  
✅ **CDN toàn cầu**  
✅ **Không giới hạn bandwidth**  

## 🛠️ **Bước 1: Tạo GitHub Repository**

### **1.1. Tạo repository mới**
1. Truy cập [GitHub.com](https://github.com)
2. Click "New repository"
3. Đặt tên: `pharma-web`
4. Chọn "Public" (miễn phí)
5. Click "Create repository"

### **1.2. Clone repository về máy**
```bash
git clone https://github.com/YOUR_USERNAME/pharma-web.git
cd pharma-web
```

## 📤 **Bước 2: Push code lên GitHub**

### **2.1. Thêm files**
```bash
# Thêm tất cả files
git add .

# Commit
git commit -m "Initial commit: Pharma Web website"

# Push lên GitHub
git push -u origin main
```

### **2.2. Kiểm tra repository**
Truy cập `https://github.com/YOUR_USERNAME/pharma-web` để xem code đã được upload.

## ⚙️ **Bước 3: Cấu hình GitHub Pages**

### **3.1. Bật GitHub Pages**
1. Vào repository trên GitHub
2. Click tab "Settings"
3. Scroll xuống "Pages" (sidebar bên trái)
4. Chọn "Deploy from a branch"
5. Chọn branch: `main`
6. Chọn folder: `/ (root)`
7. Click "Save"

### **3.2. Bật GitHub Actions**
1. Vào tab "Actions"
2. Click "Enable Actions"
3. Cho phép GitHub Actions chạy

## 🔄 **Bước 4: Tự động Deploy**

### **4.1. GitHub Actions Workflow**
File `.github/workflows/deploy.yml` đã được tạo sẵn:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Build with Next.js
        run: npm run build
      
      - name: Deploy to GitHub Pages
        uses: actions/deploy-pages@v4
```

### **4.2. Kiểm tra Actions**
1. Vào tab "Actions"
2. Xem workflow "Deploy to GitHub Pages"
3. Đợi build hoàn thành (khoảng 2-3 phút)

## 🌐 **Bước 5: Truy cập Website**

### **5.1. URL mặc định**
```
https://YOUR_USERNAME.github.io/pharma-web
```

### **5.2. Kiểm tra deployment**
1. Vào tab "Actions"
2. Click vào workflow đã chạy
3. Xem "Deploy to GitHub Pages" job
4. Click vào URL trong output

## 🔧 **Cập nhật Website**

### **6.1. Cập nhật nội dung**
```bash
# Chỉnh sửa JSON files trong src/data/
# Ví dụ: src/data/homepage.json

# Commit changes
git add .
git commit -m "Update homepage content"

# Push lên GitHub
git push origin main
```

### **6.2. Tự động deploy**
- GitHub Actions sẽ tự động build và deploy
- Mất khoảng 2-3 phút để cập nhật

## 🎨 **Custom Domain (Tùy chọn)**

### **7.1. Mua domain**
- Mua domain từ Namecheap, GoDaddy, etc.
- Hoặc sử dụng domain miễn phí (.tk, .ml)

### **7.2. Cấu hình DNS**
1. Vào GitHub repository Settings > Pages
2. Nhập custom domain
3. Tạo file `CNAME` trong repository
4. Cấu hình DNS records:
   ```
   Type: CNAME
   Name: @
   Value: YOUR_USERNAME.github.io
   ```

## 📊 **Monitoring & Analytics**

### **8.1. GitHub Insights**
- Vào tab "Insights"
- Xem traffic, views, clones

### **8.2. Google Analytics**
1. Tạo Google Analytics account
2. Thêm tracking code vào `src/app/layout.tsx`

## 🚨 **Troubleshooting**

### **Lỗi thường gặp:**

#### **1. Build failed**
```bash
# Kiểm tra lỗi locally
npm run build

# Fix lỗi TypeScript
npm run type-check

# Fix lỗi ESLint
npm run lint
```

#### **2. 404 Error**
- Kiểm tra file `next.config.js`
- Đảm bảo `trailingSlash: true`
- Kiểm tra GitHub Pages settings

#### **3. Assets không load**
- Kiểm tra base path trong `next.config.js`
- Đảm bảo images được optimize

#### **4. Actions không chạy**
- Kiểm tra permissions trong repository settings
- Đảm bảo Actions được enable

## 📱 **Performance Tips**

### **9.1. Tối ưu hóa**
- Sử dụng Next.js Image component
- Enable gzip compression
- Minify CSS/JS
- Optimize images

### **9.2. SEO**
- Meta tags đã được cấu hình
- Sitemap tự động generate
- Open Graph tags
- Twitter Cards

## 🔒 **Security**

### **10.1. HTTPS**
- GitHub Pages tự động cung cấp HTTPS
- Không cần cấu hình thêm

### **10.2. Content Security Policy**
- Đã được cấu hình trong Next.js
- Bảo vệ khỏi XSS attacks

## 📈 **Scaling**

### **11.1. Traffic cao**
- GitHub Pages có CDN toàn cầu
- Không giới hạn bandwidth
- Tự động scale

### **11.2. Custom solutions**
- Có thể migrate lên Vercel/Netlify
- Hoặc AWS S3 + CloudFront

## 🎉 **Kết quả**

Sau khi hoàn thành, bạn sẽ có:

✅ **Website live**: `https://YOUR_USERNAME.github.io/pharma-web`  
✅ **Tự động deploy** khi push code  
✅ **HTTPS bảo mật**  
✅ **Performance cao**  
✅ **SEO optimized**  
✅ **Mobile responsive**  

---

**🎊 Chúc mừng! Website của bạn đã được deploy thành công lên GitHub Pages!**
