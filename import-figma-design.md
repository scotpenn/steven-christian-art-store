# Figma设计导入指南

## 📋 导出清单

### 🖼️ 图片资源
- [ ] Logo (SVG + PNG, 多种尺寸)
- [ ] Hero横幅图片 (1920x800px+)
- [ ] 产品展示图片
- [ ] 背景纹理/图案
- [ ] 装饰元素

### 🎨 设计令牌
- [ ] 主色调色板
- [ ] 字体规范
- [ ] 间距系统
- [ ] 阴影效果
- [ ] 边框圆角

### 📱 响应式断点
- [ ] 桌面版设计 (1200px+)
- [ ] 平板版设计 (768-1199px)
- [ ] 手机版设计 (320-767px)

## 🚀 导入步骤

### 步骤1: 导出Figma资源
1. 选择需要导出的图层
2. 右下角"Export" → 选择格式和倍数
3. 建议导出: @1x, @2x, @3x (移动端适配)

### 步骤2: 组织文件结构
```
dawn/assets/
├── images/
│   ├── logo/
│   ├── hero/
│   ├── products/
│   └── backgrounds/
├── icons/
└── design-tokens/
    ├── colors.css
    ├── typography.css
    └── spacing.css
```

### 步骤3: 提取设计代码
在Figma中选择元素 → Code面板 → 复制CSS

### 步骤4: 适配到Shopify Liquid
将CSS样式集成到Dawn主题文件中

## 📝 设计规范记录

### 颜色系统
```css
:root {
  /* 从Figma复制的颜色值 */
  --color-primary: #FAF8F5;    /* 奶白色背景 */
  --color-text: #333333;       /* 深灰文字 */
  --color-accent: #BDB28A;     /* 金色点缀 */
  --color-secondary: ;         /* 次要颜色 */
}
```

### 字体系统
```css
:root {
  /* 从Figma复制的字体设置 */
  --font-heading: 'Playfair Display', serif;
  --font-body: 'Lato', sans-serif;
  --font-size-h1: ;
  --font-size-body: ;
}
```

### 间距系统
```css
:root {
  /* 从Figma复制的间距值 */
  --spacing-xs: ;
  --spacing-sm: ;
  --spacing-md: ;
  --spacing-lg: ;
  --spacing-xl: ;
}
```

## 🛠️ 自动化工具

### Figma API获取设计令牌
```javascript
// 可以使用Figma API自动获取设计规范
const FIGMA_API_KEY = 'your-api-key';
const FILE_ID = 'your-figma-file-id';
```

### 批量处理图片
```bash
# 使用ImageMagick批量优化图片
for file in *.png; do
  magick "$file" -quality 85 -strip "optimized_$file"
done
```

## ✅ 完成检查列表
- [ ] 所有图片资源已导出并优化
- [ ] 设计令牌已提取并应用
- [ ] 响应式设计已测试
- [ ] 品牌一致性检查完成
- [ ] 性能优化完成