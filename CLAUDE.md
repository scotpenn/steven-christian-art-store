# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 沟通语言 / Communication Language
**项目主要使用中文进行沟通交流**。请用中文回复并进行技术讨论，除非特别需要英文文档或代码注释。

**Primary communication language is Chinese**. Please respond and discuss technical matters in Chinese unless specifically requiring English documentation or code comments.

## Project Overview

This is the planning repository for Steven's Christian Art E-commerce website, a Shopify-based online store for selling original Christian artwork and print-on-demand merchandise. The project is currently in the specification phase with detailed planning documents but no implementation code yet.

## Key Project Details

**Platform**: Shopify with Dawn theme (free, Online Store 2.0 architecture)
**Core Integration**: Printful for print-on-demand fulfillment
**Target**: V1.0 MVP focused on core e-commerce functionality

## Printful Integration

### API Documentation
The project includes complete Printful API documentation (`openapi (1).json`) covering:
- **Catalog API**: Browse blank products and variants, get size guides
- **Products API**: Create and manage products in Printful store
- **Orders API**: Submit and track order fulfillment
- **Ecommerce Platform Sync API**: Shopify-specific integration endpoints
- **Mockup Generator API**: Generate product mockups for store display
- **File Library API**: Manage design files and artwork
- **Webhook API**: Handle order status updates and notifications

### Key Integration Points
- **Authentication**: OAuth 2.0 with store-specific private tokens
- **Base URL**: `https://api.printful.com`
- **Rate Limits**: 120 requests/minute general, lower for resource-intensive operations
- **Shopify Sync**: Use Ecommerce Platform Sync API for seamless Shopify integration

### Implementation Workflow
1. **Setup**: Install Printful app from Shopify App Store
2. **Product Creation**: Use Sync API to create products with design files
3. **Order Processing**: Automatic fulfillment via webhooks
4. **Mockup Generation**: Generate product images for store display
5. **File Management**: Upload and organize artwork in Printful file library

## Architecture & Design Requirements

### Product Types
- **Original Art**: Unique pieces with inventory=1, special shipping profiles, custom product template (`product.original.liquid`)
- **Merchandise**: POD items through Printful integration with automated fulfillment
- **Donations**: Digital products with multiple price variants

### Core Pages & Templates
- Homepage with modular sections (hero, artist intro, featured products, email signup)
- Gallery page with lightbox functionality (`page.gallery.liquid`)
- About page with rich content
- Product pages (separate templates for originals vs merchandise)

### Technical Implementation
- **Shopify Liquid** templates and sections
- **Metafields/Metaobjects** for gallery management and structured product data
- **Dawn theme customization** through theme editor and custom CSS
- **Printful App** integration for POD products

## Design System

### Visual Identity
- **Colors**: Off-white/cream background (#FAF8F5), charcoal text (#333333), gold accents (#BDB28A)
- **Typography**: Serif for headlines (Playfair Display/Lora), Sans-serif for body (Lato/Montserrat)
- **Style**: Reverent, minimalist, elegant, contemplative

### Key Features
- Mobile-first responsive design
- Watermarked gallery images
- Certificate of authenticity for originals
- Special shipping profiles for high-value artwork
- Email subscription integration

## Development Commands

### Theme Development
```bash
# Start local development server
shopify theme dev

# Deploy theme to store
shopify theme push

# Pull latest theme from store
shopify theme pull

# Create new theme
shopify theme init [name] --clone-url https://github.com/Shopify/dawn.git

# Check theme for errors and best practices
shopify theme check

# Package theme for upload
shopify theme package
```

### Theme Tools (available in theme-tools/)
The project includes Shopify's theme development tools for:
- **Theme Check**: Linter for Liquid/HTML validation
- **Prettier Plugin Liquid**: Code formatter for Liquid templates  
- **Language Server**: VS Code integration for Liquid syntax support
- **LiquidHTML Parser**: Core parsing engine for theme tools

### Local Development Setup
1. Install Shopify CLI: `npm install -g @shopify/cli @shopify/theme`
2. Navigate to `dawn/` directory for theme development
3. Connect to Shopify store: `shopify theme dev --store [your-store]`
4. Use theme-tools for enhanced development experience in VS Code

## Content Requirements

- All artwork images must include watermarks
- Product descriptions require structured data (materials, dimensions, year, inspiration)
- Gallery items need associated stories and scripture references
- Professional photography of artist and artwork from multiple angles

## Success Metrics

- Google PageSpeed mobile score > 70
- Fully functional order flow for both product types
- Admin-friendly content management without technical support
- Printful integration testing for automated fulfillment

## Claude Context System

### 系统概述 / System Overview
项目集成了Claude Context System (`claude-context-system/`)，提供跨会话的智能项目上下文管理：

- **跨会话状态持久化**: 在不同对话中保持项目状态和进度
- **模块化开发管理**: 独立的功能模块上下文管理
- **知识库积累**: 记录开发模式和最佳实践
- **自动化管理**: 通过脚本简化常见项目管理任务

### 可用命令 / Available Commands
```bash
# 基本命令
claude-init                    # 初始化.claude系统
claude-init --list-templates   # 查看可用模板
claude-init --version          # 检查版本

# 项目类型
claude-init --type nextjs      # Next.js项目
claude-init --type python      # Python项目
claude-init --type shopify     # Shopify主题项目

# 高级选项
claude-init --minimal          # 最小安装
claude-init --with-tools       # 包含开发工具
claude-init --english          # 英文优先模式
```

### 项目结构
```
Steven-gallery/
├── .claude/                   # 🧠 Claude上下文管理系统
│   ├── PROJECT.md            # 项目概述
│   ├── CONTEXT.md            # 当前上下文
│   ├── STATE.md              # 状态持久化
│   ├── context/              # 上下文管理
│   ├── templates/            # 模板库
│   ├── scripts/              # 管理脚本
│   └── rules/                # 规则文件
└── claude-project-config.json # 项目配置
```

## 已完成的定制化功能

### 🎨 主题定制
- **自定义CSS**: `steven-art-custom.css` - 完整的基督教艺术设计系统
- **颜色系统**: 奶白、深灰、金色的优雅配色方案  
- **字体系统**: Playfair Display (标题) + Lato (正文)
- **响应式设计**: 移动端优先的布局适配

### 🖼️ 专业画廊系统
- **画廊Section**: `steven-gallery.liquid` - 专业艺术作品展示
- **功能特性**: 
  - 分类筛选功能
  - Lightbox图片放大
  - 水印保护
  - 作品详情展示 (年份、媒介、尺寸、经文)
  - 购买链接集成

### 🛍️ 原创艺术品商店
- **产品模板**: `product.original-art.json` - 专为原创艺术品设计
- **产品Section**: `main-product-original.liquid` - 艺术品专用展示
- **独特功能**:
  - 真品保证标识
  - 专业包装说明  
  - 保险运输标识
  - 作品规格详情
  - 灵感经文展示

### 👨‍🎨 艺术家介绍系统
- **页面模板**: `page.about-artist.json` - 艺术家专页
- **介绍Section**: `steven-artist-profile.liquid` - 完整艺术家档案
- **包含内容**:
  - 艺术家头像和简介
  - 社交媒体链接
  - 艺术历程展示
  - 创作理念和经文
  - 技法和风格说明

### 🏠 定制首页
- **首页模板**: `index.json` - 专为Steven艺术商店设计
- **页面结构**:
  - Hero横幅 (艺术家介绍)
  - 信仰艺术说明
  - 精选原创作品
  - 灵感经文引用
  - 艺术衍生精品
  - 邮件订阅

### 📱 移动端优化
- 响应式画廊网格
- 触摸友好的导航
- 移动端优化的产品展示
- 适配小屏幕的艺术家介绍

## 📋 部署准备

### Shopify配置文件
- `shopify-setup-guide.md` - 完整的Shopify设置指南
- 产品集合配置
- Metafields设置
- Printful集成说明
- 导航和SEO配置

### 必需设置
1. **产品集合**: original-masterpieces, art-merchandise
2. **产品类型**: Original Artwork, Canvas Print, Apparel
3. **Metafields**: 作品年份、媒介、尺寸、经文等
4. **页面**: gallery, about-artist, commissions
5. **导航**: 主菜单和页脚菜单配置

## Future Roadmap (V2.0)

- Product customization tools
- Blog functionality for content marketing  
- Social media shopping integration
- Multi-language/currency support
- Commission request system
- Virtual gallery tours
- Artist newsletter automation