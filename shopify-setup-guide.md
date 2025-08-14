# Steven基督教艺术商店 - Shopify设置指南

## 📦 产品集合配置

### 1. 必需的产品集合 (Collections)

在Shopify后台创建以下集合：

#### 原创艺术品集合
- **集合名称**: `original-masterpieces` (Handle: `original-masterpieces`)
- **显示名称**: "精选原创作品"
- **描述**: "独一无二的原创艺术品，每件作品都有其独特的故事和灵感来源"
- **集合类型**: 手动
- **产品模板**: `product.original-art`

#### 艺术衍生品集合  
- **集合名称**: `art-merchandise` (Handle: `art-merchandise`)
- **显示名称**: "艺术衍生精品"
- **描述**: "将Steven的艺术带入日常生活，精美的印刷品和生活用品"
- **集合类型**: 自动 (标签包含: `merchandise`, `print`)
- **产品模板**: `product` (默认)

#### Steven代表作集合
- **集合名称**: `stevens-masterpieces` (Handle: `stevens-masterpieces`)
- **显示名称**: "Steven代表作品"
- **描述**: "展现Steven艺术风格演变和信仰表达深度的重要作品"
- **集合类型**: 手动
- **产品模板**: `product.original-art`

### 2. 产品标签系统

#### 原创艺术品标签
- `original-art` - 原创艺术品
- `oil-painting` - 油画
- `watercolor` - 水彩
- `acrylic` - 丙烯画
- `framed` - 已装裱
- `unframed` - 未装裱
- `large-format` - 大幅作品
- `biblical-theme` - 圣经主题
- `nature-theme` - 自然主题
- `portrait` - 肖像画
- `landscape` - 风景画

#### 衍生品标签
- `merchandise` - 衍生品
- `print` - 印刷品
- `canvas-print` - 画布印刷
- `poster` - 海报
- `greeting-card` - 贺卡
- `t-shirt` - T恤
- `mug` - 马克杯
- `phone-case` - 手机壳
- `tote-bag` - 帆布袋

### 3. 产品类型 (Product Types)

- `Original Artwork` - 原创艺术品
- `Canvas Print` - 画布印刷
- `Paper Print` - 纸质印刷
- `Apparel` - 服装
- `Accessories` - 配饰
- `Home Decor` - 家居装饰
- `Stationery` - 文具用品
- `Digital Download` - 数字下载 (用于捐赠)

## 🎨 产品设置指南

### 原创艺术品设置

#### 必需的Metafields
在Shopify后台设置以下自定义字段：

```
命名空间: custom
字段:
- artwork_year (单行文本) - 创作年份
- artwork_medium (单行文本) - 创作媒介  
- artwork_dimensions (单行文本) - 作品尺寸
- artwork_frame (单行文本) - 装裱状态
- scripture_inspiration (多行文本) - 灵感经文
- certificate_included (布尔值) - 包含真品证书
- insurance_shipping (布尔值) - 保险运输
```

#### 库存设置
- **数量**: 1 (原创作品唯一性)
- **追踪库存**: 是
- **库存为0时继续销售**: 否

#### 运费设置
- 创建专门的"原创艺术品运费配置"
- 包含保险和特殊包装费用
- 支持国际运输

### 衍生品设置 (通过Printful)

#### Printful集成步骤
1. 安装Printful Shopify应用
2. 连接Printful账户
3. 在Printful中创建产品设计
4. 同步到Shopify商店
5. 设置自动履约

#### 推荐的POD产品
- **服装类**: T恤、卫衣、帽子
- **家居类**: 画布印刷、海报、抱枕
- **配饰类**: 手机壳、帆布袋、水杯
- **文具类**: 笔记本、贺卡、书签

### 捐赠产品设置

#### 数字产品配置
- **产品类型**: Digital Download
- **需要配送**: 否
- **重量**: 0
- **多属性**: 不同捐赠金额 ($25, $50, $100, $200, 自定义)

## 📄 页面配置

### 必需页面
1. **画廊页面** (Handle: `gallery`)
   - 模板: `page.gallery`
   - 内容: 使用Steven Gallery section

2. **关于艺术家** (Handle: `about-artist`)  
   - 模板: `page.about-artist`
   - 内容: 艺术家介绍和历程

3. **委托创作** (Handle: `commissions`)
   - 模板: `page` (默认)
   - 内容: 委托创作说明和联系方式

4. **运输政策** (Handle: `shipping-policy`)
   - 特别说明原创艺术品的特殊运输要求

5. **退换货政策** (Handle: `return-policy`)
   - 原创艺术品的特殊退换货条款

## 🎯 导航菜单配置

### 主导航
```
- 首页 (/)
- 原创作品 (/collections/original-art)
- 艺术衍生品 (/collections/art-merchandise)  
- 画廊 (/pages/gallery)
- 关于Steven (/pages/about-artist)
- 联系我们 (/pages/contact)
```

### 页脚导航
```
关于我们:
- 艺术家介绍 (/pages/about-artist)
- 委托创作 (/pages/commissions)
- 联系我们 (/pages/contact)

客户服务:
- 运输政策 (/pages/shipping-policy)
- 退换货政策 (/pages/return-policy)
- 常见问题 (/pages/faq)

关注我们:
- Instagram链接
- Facebook链接
- 邮件订阅
```

## 🔧 主题设置

### 颜色方案配置
在主题编辑器中设置：
- **背景色**: #FAF8F5 (奶白色)
- **文字色**: #333333 (深灰)
- **强调色**: #BDB28A (金色)
- **次要色**: #F0F0F0 (浅灰)

### 字体设置
- **标题字体**: Playfair Display
- **正文字体**: Lato
- 在主题设置中上传或链接Google Fonts

### Logo和品牌
- 上传Steven的Logo (建议SVG格式)
- 设置Favicon
- 配置品牌颜色

## 📧 邮件模板定制

### 订单确认邮件
- 添加基督教艺术商店的品牌元素
- 包含作品介绍和艺术家信息
- 对原创艺术品添加特殊说明

### 发货通知
- 原创艺术品包含保险和追踪信息
- 衍生品通过Printful自动发送

## 💳 支付和结账设置

### 支付方式
- Shopify Payments (信用卡)
- PayPal
- Apple Pay / Google Pay
- 银行转账 (大额原创作品)

### 税务设置
- 根据所在地区配置税率
- 艺术品可能有特殊税务考虑

### 运费计算
- 原创艺术品: 按重量和保险价值计算
- 衍生品: Printful自动计算
- 提供免费运输阈值设置

## 🚀 上线前检查清单

- [ ] 所有产品集合已创建
- [ ] 产品模板正确分配
- [ ] Printful集成测试完成
- [ ] 颜色和字体主题应用
- [ ] 所有页面内容完整
- [ ] 导航菜单配置正确
- [ ] 支付方式测试通过
- [ ] 邮件模板检查
- [ ] 移动端响应式测试
- [ ] SEO设置完成
- [ ] 法律页面(隐私政策等)完成

## 📱 移动端优化

- 确保所有自定义section在移动端正常显示
- 测试画廊的触摸导航
- 验证产品图片缩放功能
- 检查结账流程的移动端体验

## 🔍 SEO优化设置

### 产品SEO
- 原创艺术品: 包含艺术家名字、作品名称、媒介
- 衍生品: 强调设计来源和质量
- 所有产品添加Alt文本

### 页面SEO  
- 首页: "Steven基督教艺术 - 原创信仰艺术作品"
- 画廊: "Steven基督教艺术画廊 - 探索信仰艺术"
- 关于页面: "认识基督教艺术家Steven - 艺术家介绍"

### 结构化数据
- 艺术家信息
- 作品详情
- 评价和评分 (如果启用)