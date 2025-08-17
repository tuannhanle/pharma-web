# 🌐 Pharma Web - Website Dược Phẩm

Website tĩnh được xây dựng với Next.js cho ngành dược phẩm, sử dụng hệ thống quản lý nội dung JSON.

## 🚀 **Live Demo**

🌐 **Website**: [https://your-username.github.io/pharma-web](https://your-username.github.io/pharma-web)

## ✨ **Tính năng**

- 🎨 **Glassmorphism Design** - Giao diện hiện đại với hiệu ứng kính
- 📱 **Responsive** - Tối ưu cho mọi thiết bị
- ⚡ **Static Generation** - Tốc độ tải nhanh
- 🔧 **JSON Content Management** - Dễ dàng cập nhật nội dung
- 🌍 **SEO Optimized** - Tối ưu cho công cụ tìm kiếm
- ♿ **Accessibility** - Hỗ trợ người khuyết tật

## 🛠️ **Công nghệ**

- **Framework**: Next.js 14
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui
- **Icons**: Lucide React
- **Deployment**: GitHub Pages
- **Content**: JSON files

## 📁 **Cấu trúc dự án**

```
pharma-web/
├── src/
│   ├── app/                 # Next.js App Router
│   ├── components/          # React components
│   ├── data/               # JSON content files
│   └── lib/                # Utilities
├── public/                 # Static assets
├── .github/workflows/      # GitHub Actions
└── dist/                   # Build output
```

## 🚀 **Cài đặt & Chạy**

### **Yêu cầu**
- Node.js 18+
- npm hoặc yarn

### **Cài đặt**
```bash
# Clone repository
git clone https://github.com/your-username/pharma-web.git
cd pharma-web

# Cài đặt dependencies
npm install

# Chạy development server
npm run dev
```

### **Build**
```bash
# Build cho production
npm run build

# Xem static export
npm run export
```

## 📝 **Quản lý nội dung**

Tất cả nội dung được quản lý qua JSON files trong `src/data/`:

- `homepage.json` - Trang chủ
- `header.json` - Navigation
- `footer.json` - Footer
- `portfolio.json` - Portfolio
- `blog.json` - Blog posts
- `clinical-pharmacy.json` - Dịch vụ dược phẩm
- `content-writing.json` - Dịch vụ viết nội dung

### **Cập nhật nội dung**
1. Chỉnh sửa file JSON tương ứng
2. Commit và push lên GitHub
3. GitHub Actions sẽ tự động build và deploy

## 🌐 **Deploy**

Website được deploy tự động lên GitHub Pages thông qua GitHub Actions.

### **Manual Deploy**
```bash
# Build
npm run build

# Deploy lên GitHub Pages
npm run deploy
```

## 📊 **Performance**

- **Lighthouse Score**: 95+
- **Bundle Size**: 4.0MB
- **Load Time**: < 2s
- **SEO Score**: 100

## 🎨 **Design System**

### **Colors**
- Primary: `#3B82F6` (Blue)
- Secondary: `#06B6D4` (Cyan)
- Success: `#10B981` (Green)
- Warning: `#F59E0B` (Yellow)
- Error: `#EF4444` (Red)

### **Typography**
- Font: Inter
- Weights: 400, 500, 600, 700
- Sizes: 12px - 72px

### **Components**
- Glassmorphism cards
- Gradient backgrounds
- Smooth animations
- Hover effects

## 🔧 **Development**

### **Scripts**
```bash
npm run dev          # Development server
npm run build        # Production build
npm run export       # Static export
npm run lint         # ESLint
npm run type-check   # TypeScript check
```

### **Code Style**
- ESLint configuration
- Prettier formatting
- TypeScript strict mode
- Component-based architecture

## 📱 **Responsive Breakpoints**

- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 🌍 **SEO Features**

- Meta tags
- Open Graph
- Twitter Cards
- Structured data
- Sitemap
- Robots.txt

## 🔒 **Security**

- No server-side code
- No database connections
- No API keys exposed
- HTTPS enforced

## 🤝 **Contributing**

1. Fork repository
2. Tạo feature branch
3. Commit changes
4. Push to branch
5. Tạo Pull Request

## 📄 **License**

MIT License - xem file [LICENSE](LICENSE) để biết thêm chi tiết.

## 📞 **Liên hệ**

- **Website**: [https://your-username.github.io/pharma-web](https://your-username.github.io/pharma-web)
- **Email**: info@pharmawebglobal.com
- **GitHub**: [@your-username](https://github.com/your-username)

---

**⭐ Nếu dự án này hữu ích, hãy cho chúng tôi một star!**
