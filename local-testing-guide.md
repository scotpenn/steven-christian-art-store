# Steven艺术商店 - 本地测试指南

## 🛠️ 本地开发环境设置

### 方法1: Shopify CLI 本地开发 (推荐)

#### 1. 安装Shopify CLI
```bash
# 使用Homebrew安装 (macOS)
brew install shopify-cli

# 或使用npm安装
npm install -g @shopify/cli @shopify/theme
```

#### 2. 验证安装
```bash
shopify version
```

#### 3. 登录Shopify
```bash
shopify auth login
```

#### 4. 连接到开发商店
你需要一个Shopify合作伙伴账户和开发商店：
```bash
# 创建开发商店 (如果还没有)
# 访问 https://partners.shopify.com 创建

# 在项目目录中初始化
cd "/Users/scotpan/Vibe Commercial/Steven-gallery/dawn"
shopify theme dev --store your-dev-store.myshopify.com
```

#### 5. 启动本地开发服务器
```bash
# 在dawn目录中运行
shopify theme dev

# 或者指定特定商店
shopify theme dev --store steven-art-dev.myshopify.com
```

### 方法2: 主题预览 (简单快速)

#### 1. 上传到开发商店
```bash
# 打包主题
cd "/Users/scotpan/Vibe Commercial/Steven-gallery/dawn"
zip -r steven-art-theme.zip . -x "*.git*" "*.DS_Store*" "node_modules/*"

# 或使用Shopify CLI上传
shopify theme push --development
```

#### 2. 在线预览
- 登录Shopify后台
- 在线商店 → 主题
- 预览主题

### 方法3: 静态文件预览 (有限功能)

如果只是想快速查看样式，可以创建HTML预览：

#### 创建预览HTML文件
```bash
cd "/Users/scotpan/Vibe Commercial/Steven-gallery"
mkdir theme-preview
```

## 🧪 测试环境配置

### 1. 开发商店设置

在Shopify Partners后台创建开发商店时选择：
- **商店类型**: Development store
- **数据**: Start with test data (包含示例产品)
- **主题**: Dawn

### 2. 测试数据准备

#### 创建测试产品
```bash
# 原创艺术品示例
产品名称: "神的光辉" 
类型: Original Artwork
价格: $1200
库存: 1
标签: original-art, oil-painting, biblical-theme

# 衍生品示例  
产品名称: "信仰之光 帆布印刷"
类型: Canvas Print  
价格: $45
标签: merchandise, canvas-print
```

#### 设置Metafields
```bash
# 为原创艺术品添加自定义字段
artwork_year: "2024"
artwork_medium: "油画" 
artwork_dimensions: "60 x 80 cm"
scripture_inspiration: "你们是世上的光"
```

### 3. 主题功能测试清单

#### ✅ 首页测试
- [ ] Hero横幅显示正常
- [ ] 艺术家介绍section加载
- [ ] 精选产品展示
- [ ] 灵感经文显示  
- [ ] 邮件订阅功能

#### ✅ 画廊页面测试
- [ ] 画廊网格布局正常
- [ ] 筛选功能工作
- [ ] Lightbox图片放大
- [ ] 水印显示
- [ ] 作品详情展示
- [ ] 移动端响应式

#### ✅ 产品页面测试
- [ ] 原创艺术品模板应用
- [ ] 产品图片gallery
- [ ] 作品规格显示
- [ ] 灵感经文显示
- [ ] 购买按钮功能
- [ ] 库存状态显示

#### ✅ 艺术家页面测试
- [ ] 艺术家头像显示
- [ ] 社交媒体链接
- [ ] 艺术历程展示
- [ ] 艺术家自述
- [ ] CTA按钮功能

#### ✅ 样式和交互测试
- [ ] 自定义CSS加载
- [ ] 颜色方案应用
- [ ] 字体正常显示
- [ ] 悬停效果
- [ ] 动画过渡
- [ ] 响应式布局

## 🚀 快速启动命令

### 一键启动本地开发
```bash
# 导航到主题目录
cd "/Users/scotpan/Vibe Commercial/Steven-gallery/dawn"

# 检查Shopify CLI
shopify version

# 启动开发服务器
shopify theme dev --store your-store.myshopify.com

# 或者简化版本 (如果已经配置过)
shopify theme dev
```

### 常用开发命令
```bash
# 检查主题
shopify theme check

# 推送到开发环境
shopify theme push --development

# 拉取线上主题
shopify theme pull

# 查看主题列表
shopify theme list
```

## 🔧 开发环境配置

### VS Code集成
安装Shopify Liquid扩展：
```bash
# VS Code扩展
- Shopify Liquid
- Liquid Languages Support  
- Theme Check (自动错误检查)
```

### 浏览器开发工具
- Chrome DevTools进行响应式测试
- 测试不同设备尺寸
- 检查网络性能
- 调试JavaScript

## 📱 移动端测试

### 测试设备
- iPhone (Safari)
- Android (Chrome) 
- iPad (Safari)
- 不同屏幕尺寸

### 测试要点
- 触摸导航
- 图片缩放
- 表单输入
- 结账流程

## 🐛 常见问题解决

### 1. CLI连接问题
```bash
# 重新认证
shopify auth logout
shopify auth login

# 检查网络连接
ping shopify.com
```

### 2. 主题编译错误
```bash
# 检查Liquid语法
shopify theme check

# 查看详细错误
shopify theme dev --verbose
```

### 3. 样式不生效
- 检查CSS文件路径
- 确认资源正确引用
- 清除浏览器缓存

### 4. 开发商店限制
- 最多3个开发商店
- 定期清理不用的商店
- 使用Partners账户管理

## 📋 测试完成检查

完成本地测试后确认：
- [ ] 所有页面正常加载
- [ ] 自定义功能工作正常
- [ ] 移动端适配良好
- [ ] 性能表现可接受
- [ ] 无JavaScript错误
- [ ] 无CSS样式冲突
- [ ] Liquid模板正确渲染