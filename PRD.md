PRD: Shopify 网店 - Steven的基督教艺术品商店 V1.0
文档状态: 草稿
版本: 1.0
日期: 2025年8月13日
作者: Gemini (根据项目讨论生成)

1. 项目简介 (Overview)
本项目旨在为基督教艺术家Steven创建一个专业的线上销售平台。平台将用于销售其宗教题材的原创画作，并通过与Printful集成的按需打印（POD）服务销售相关衍生品。项目的最终目标是为艺术家提供可持续的收入，支持其艺术创作，并将其作品和信息传递给更广泛的受众。

平台: Shopify

基础模板: Dawn (免费，Online Store 2.0架构)

核心集成: Printful (用于衍生品的生产和发货)

2. 项目目标 (Goals & Objectives)
2.1. 商业目标
建立一个专业、可信的艺术家个人品牌网站。

开拓“原创艺术品”和“衍生品”两个收入渠道。

通过捐赠功能，为艺术家提供直接的财务支持。

触达并服务于对基督教艺术和改革宗神学感兴趣的目标社群。

2.2. 产品技术目标
成功上线一个功能完整、响应式设计、移动端优先的电商网站。

实现Shopify与Printful的无缝对接，自动化处理衍生品订单的生产与物流。

网站视觉风格（UI）需符合艺术家庄重、虔诚的艺术调性。

确保网站后台结构清晰，便于非技术人员（如艺术家本人）未来管理内容和产品。

3. 项目范围 (Scope)
3.1. 范围内 (In-Scope for V1.0)
店铺搭建: 初始化Shopify店铺，完成基本设置（支付、税率、域名等）。

模板定制: 基于Dawn主题进行视觉和布局的定制化修改。

核心页面创建:

首页 (Homepage)

关于艺术家 (About the Artist)

作品画廊 (Gallery)

商店 (Shop - 分为原作和衍生品)

联系我们 (Contact)

产品类型配置:

原创画作: 手动创建，库存为1，需要特殊的物流配置。

衍生品: 通过Printful集成同步，预设设计，自动化履约。

捐赠: 使用“数字产品”类型创建，支持不同金额。

Printful集成: 完成账户关联、产品同步、运费和账单设置。

3.2. 范围外 (Out-of-Scope for V1.0)
高级在线定制器: 用户可拖拽元素进行创作的复杂功能。此项作为V2.0目标。

多语言/多货币支持: 初期仅支持单一语言（中文或英文）和单一货币（如美元或加元）。

复杂的自定义后台功能: 超出Shopify App和主题编辑器范围的开发。

内容创作: 产品的文字描述、艺术家的故事、博客文章等内容将由项目方提供。

4. 功能需求详述 (Feature Requirements)
F1: 全局模板定制 (Dawn Theme Customization)
需求:

视觉风格: 整体风格应简洁、明亮、庄重。避免过于花哨的动画和颜色。

色彩: 定义一个主色板（如白色、米白、深灰、点缀金色），并应用到全局元素（按钮、链接、标题）。

字体: 选择1-2种易于阅读的衬线体（Serif，用于标题，营造经典感）和非衬线体（Sans-serif，用于正文）。

页头/页脚 (Header/Footer): 页头包含Logo、主导航、购物车图标。页脚包含次级链接（如隐私政策、退换货政策）、社交媒体链接和订阅邮件列表的表单。

技术实现:

使用Shopify主题编辑器（Theme Editor）完成绝大部分颜色、字体、Logo的设置。

对间距、特定元素的样式，可通过 base.css 或自定义CSS部分进行微调。

F2: 核心页面模块 (Core Page Modules)
页面/模块	需求描述	技术实现建议
首页 (Homepage)	1. 顶部是一个高质量的英雄横幅(Hero Banner)，展示Steven的代表作或他在创作中的场景。<br>2. 简短介绍艺术家和其使命。<br>3. 精选产品区域，分别展示“最新原作”和“热门衍生品”。<br>4. 引导至“作品画廊”的视觉模块。<br>5. 邮件订阅入口。	使用Dawn主题的模块化功能，通过拖拽和配置Image with text、Featured collections、Email signup等Section来搭建。
作品画廊 (Gallery)	1. 以网格(Grid)或砌体(Masonry)布局展示作品。<br>2. 非销售导向，纯粹用于艺术展示，可包含已售或非卖品。<br>3. 点击图片后，应有灯箱(Lightbox)效果或跳转到详情页，展示大图、作品名称、灵感经文和创作故事。<br>4. 所有图片必须添加统一风格的水印。	1. 创建一个新的页面模板page.gallery.liquid。<br>2. 使用Metafields或Metaobjects为每个画廊作品创建条目，存储图片、标题、描述等信息。<br>3. 在模板中循环读取Metaobjects并渲染。这样易于未来管理，无需硬编码。
关于艺术家 (About)	1. 包含艺术家的专业照片。<br>2. 详细的个人见证、艺术使命和神学背景介绍。<br>3. 格式化的文本，段落清晰，可读性强。	使用标准的Shopify页面(Page)，通过富文本编辑器(Rich Text Editor)输入和排版内容。
产品列表页 (Collections)	1. 分为“原创画作”和“衍生精品”两个主要的集合(Collection)。<br>2. 提供筛选（如按类别）和排序（如按价格）功能。	使用Shopify的集合功能自动或手动管理产品。Dawn主题自带筛选和排序功能，确保其被启用。

Export to Sheets
F3: 产品类型配置 (Product Types Configuration)
产品类型	需求描述	技术实现建议
原创画作 (Original Art)	1. 唯一性: 库存必须为1。<br>2. 产品信息: 必须包含材质、尺寸、创作年份、是否带框等结构化信息。<br>3. 图片: 提供多角度、高清晰度的照片。<br>4. 物流: 采用特殊的、有保险的运费计算方式。	1. 创建一个新的产品模板product.original.liquid以实现独特布局。<br>2. 使用Metafields定义“材质”、“尺寸”等字段，并在产品模板中调用，使信息展示更规范。<br>3. 在Shopify后台设置一个专门的发货预设(Shipping Profile)，为这类产品配置高价值物品的运费规则。
衍生品 (Merchandise)	1. 自动化: 从下单到发货全程由Printful自动处理。<br>2. 产品页面: 展示Printful提供的产品模型图(Mockup)，并提供尺码、颜色等选项。<br>3. 定价: 价格应覆盖Printful成本、交易费用并包含合理利润。	1. 在Printful App中完成与Shopify的连接。<br>2. 在Printful后台创建产品，选择商品、上传设计，然后同步到Shopify。<br>3. 定价和产品描述可在Printful或Shopify中进行修改。建议在Shopify中进行最终的文案优化。
捐赠 (Donation)	1. 用户可选择固定金额进行捐赠。<br>2. 无实体发货。	1. 在Shopify中创建一个新产品。<br>2. 将产品类型设置为“数字商品或服务”，取消勾选“需要配送”。<br>3. 使用产品的多属性(Variants)功能创建不同的捐赠金额选项，如$10, $25, $50。

Export to Sheets
5. 技术栈与集成 (Tech Stack & Integrations)
平台: Shopify

主题: Dawn (确保使用最新版本以获得最佳性能和兼容性)

核心应用: Printful: Print on Demand

代码: HTML, CSS, Shopify Liquid。避免使用会影响长期维护的复杂JavaScript，除非绝对必要。

6. 衡量标准 (Success Metrics)
上线: 网站在[待定日期]前无重大Bug成功上线。

性能: Google PageSpeed Insights移动端得分 > 70。

功能: 所有V1.0功能点按需实现，订单流程（包括原作和衍生品）测试通过。

易用性: 艺术家或运营者可以在没有技术支持的情况下，独立完成添加/修改产品和页面内容。

7. 未来规划 (Future Work / V2.0)
产品定制器: 调研并集成一个允许用户从预设的Steven艺术元素库中进行选择和组合的App (e.g., Product Personalizer)。

内容营销: 开启Shopify博客功能，定期发布与艺术、信仰相关的文章。

社群功能: 探索与社交媒体（Instagram Shopping, Facebook Shops）的深度集成。