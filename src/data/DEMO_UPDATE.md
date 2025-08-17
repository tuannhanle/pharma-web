# Demo: Cập nhật nội dung từ JSON

## 🎯 **Ví dụ cập nhật Header**

### **Trước khi cập nhật:**
```json
// src/data/header.json
{
  "logo": {
    "name": "DượcSĩThư.Com",
    "badge": "Global"
  },
  "navigation": {
    "main": [
      {
        "href": "/",
        "label": "Trang chủ"
      }
    ]
  },
  "actions": {
    "primary": {
      "href": "/contact",
      "label": "Tư vấn miễn phí"
    }
  }
}
```

### **Sau khi cập nhật:**
```json
// src/data/header.json
{
  "logo": {
    "name": "DượcSĩThư.Com",
    "badge": "International"
  },
  "navigation": {
    "main": [
      {
        "href": "/",
        "label": "Home"
      }
    ]
  },
  "actions": {
    "primary": {
      "href": "/contact",
      "label": "Free Consultation"
    }
  }
}
```

## 🚀 **Kết quả:**

✅ **Logo badge** thay đổi từ "Global" → "International"  
✅ **Navigation label** thay đổi từ "Trang chủ" → "Home"  
✅ **Button text** thay đổi từ "Tư vấn miễn phí" → "Free Consultation"  

**Không cần thay đổi code React!** Chỉ cần sửa file JSON và website sẽ tự động cập nhật.

## 📝 **Các file JSON có thể cập nhật:**

### **1. Header (`src/data/header.json`)**
- Logo name và badge
- Navigation menu
- Button labels và links

### **2. Footer (`src/data/footer.json`)**
- Company name và description
- Contact information
- Social media links
- Newsletter content

### **3. Homepage (`src/data/homepage.json`)**
- Hero section content
- Services list
- Expert doctors
- Awards và testimonials

### **4. Portfolio (`src/data/portfolio.json`)**
- Project list
- Categories
- Testimonials

### **5. Blog (`src/data/blog.json`)**
- Blog posts
- Categories
- Tags

### **6. Services (`src/data/clinical-pharmacy.json`, `src/data/content-writing.json`)**
- Service descriptions
- Pricing plans
- FAQ

## 🎨 **Ví dụ thêm bài viết blog mới:**

```json
// Trong src/data/blog.json
{
  "posts": [
    {
      "id": 7,
      "title": "Bài viết mới về AI trong y tế",
      "slug": "ai-healthcare-2024",
      "excerpt": "Khám phá ứng dụng AI trong chẩn đoán y tế",
      "category": "trends",
      "tags": ["AI", "Y tế", "Công nghệ"],
      "author": "Dr. Sarah Johnson",
      "date": "2024-01-25",
      "featured": true
    }
  ]
}
```

## 🔧 **Lợi ích của hệ thống:**

1. **Không cần developer** để cập nhật nội dung
2. **Cập nhật nhanh** - chỉ cần sửa JSON
3. **Type safety** - TypeScript đảm bảo cấu trúc đúng
4. **Tái sử dụng** - dữ liệu dùng được ở nhiều nơi
5. **Quản lý tập trung** - tất cả nội dung ở một chỗ

## ⚡ **Quy trình cập nhật:**

1. Mở file JSON tương ứng
2. Sửa nội dung cần thiết
3. Lưu file
4. Website tự động cập nhật khi build

**Hệ thống đã sẵn sàng để quản lý nội dung chuyên nghiệp!** 🚀
