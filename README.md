# Steven's Christian Art E-commerce Store

A complete Shopify theme for Steven's Christian art gallery and e-commerce store, built on the Dawn theme with extensive customizations for art sales and donations.

## 🎨 Project Overview

This project creates a professional e-commerce platform for a Christian artist, featuring:
- **Original artwork sales** with certificate of authenticity
- **Print-on-demand merchandise** through Printful integration
- **Donation system** with giving stories
- **Professional gallery** with lightbox and filtering
- **Artist portfolio** and storytelling

## 📁 Project Structure

```
Steven-gallery/
├── dawn/                      # Main Shopify theme (Dawn customized)
│   ├── assets/               # CSS, JS, images
│   ├── sections/             # Custom Liquid sections
│   ├── templates/            # Page templates
│   └── ...
├── claude-context-system/    # Context management system
├── theme-tools/             # Shopify theme development tools
├── docs/                    # Documentation
│   ├── shopify-setup-guide.md
│   ├── local-testing-guide.md
│   ├── testing-checklist.md
│   └── bug-fixes-log.md
├── PRD.md                   # Product Requirements Document
├── CLAUDE.md               # Claude Code instructions
└── README.md               # This file
```

## 🚀 Key Features

### 🖼️ Custom Sections Created

1. **steven-gallery.liquid** - Professional art gallery with:
   - Category filtering
   - Lightbox image viewer
   - Watermark protection
   - Scripture quotes integration

2. **steven-donation.liquid** - Donation system with:
   - Multiple preset amounts
   - Custom donation amounts
   - Purpose selection
   - Personal messages

3. **steven-giving-stories.liquid** - Community impact stories:
   - Donation stories with photos
   - Impact statistics
   - Scripture quotes
   - Call-to-action sections

4. **steven-artist-profile.liquid** - Artist introduction:
   - Biography and photo
   - Social media links
   - Artistic journey timeline
   - Mission statement

5. **main-product-original.liquid** - Original artwork product pages:
   - Certificate of authenticity
   - Professional packaging info
   - Artwork details and inspiration
   - Related artworks

### 📄 Custom Page Templates

- `page.gallery.json` - Art gallery showcase
- `page.donation.json` - Donation and giving stories
- `page.about-artist.json` - Artist profile and journey
- `product.original-art.json` - Original artwork product pages
- `index.json` - Custom homepage layout

### 🎨 Design System

- **Colors**: Cream (#FAF8F5), Charcoal (#333333), Gold (#BDB28A)
- **Typography**: Playfair Display (headings) + Lato (body)
- **Style**: Reverent, minimalist, elegant, contemplative
- **Mobile-first responsive design**

## 🛠️ Development Setup

### Prerequisites
- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli)
- Node.js
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Steven-gallery
   ```

2. **Install Shopify CLI**
   ```bash
   npm install -g @shopify/cli @shopify/theme
   ```

3. **Connect to Shopify store**
   ```bash
   cd dawn
   shopify theme dev --store your-store-name
   ```

4. **Push theme to development**
   ```bash
   shopify theme push --development
   ```

### Local Development

```bash
# Start development server
cd dawn
shopify theme dev

# Check theme for errors
shopify theme check

# Push changes
shopify theme push --development
```

## 📋 Deployment Guide

### 1. Shopify Configuration

1. **Create required pages:**
   - Gallery (`/pages/gallery`)
   - Donation (`/pages/donation`)
   - About Artist (`/pages/about-artist`)

2. **Set up product collections:**
   - `original-masterpieces` - Original artwork
   - `art-merchandise` - POD products

3. **Configure Printful integration:**
   - Install Printful app from Shopify App Store
   - Connect Printful account
   - Set up product sync

### 2. Theme Deployment

1. **Upload theme:**
   ```bash
   shopify theme push --live
   ```

2. **Configure theme settings:**
   - Upload artist images
   - Set color schemes
   - Configure donation product IDs

3. **Create navigation menus:**
   - Add Gallery, Donation, About pages to main menu
   - Configure footer menu

## 🧪 Testing

Run the complete testing checklist:
- Gallery functionality
- Donation system
- Mobile responsiveness
- Printful integration
- SEO optimization

See `testing-checklist.md` for detailed testing procedures.

## 🐛 Bug Fixes Applied

All critical errors have been resolved:
- ✅ Liquid syntax errors in image_tag filters
- ✅ JSON template format errors
- ✅ HTML tag restrictions compliance
- ✅ Theme upload validation errors

See `bug-fixes-log.md` for complete fix history.

## 📖 Documentation

- **[Shopify Setup Guide](shopify-setup-guide.md)** - Complete store configuration
- **[Local Testing Guide](local-testing-guide.md)** - Development environment setup
- **[Testing Checklist](testing-checklist.md)** - QA procedures
- **[Bug Fixes Log](bug-fixes-log.md)** - Issue resolution history

## 🎯 Success Metrics

- Google PageSpeed mobile score > 70
- Fully functional order flow for both product types
- Admin-friendly content management
- Complete Printful integration

## 📞 Support

This theme was developed with Claude Code assistance. For questions or modifications, refer to the documentation or create an issue in this repository.

## 📄 License

Copyright © 2024 Steven's Christian Art. All rights reserved.

---

*Built with ❤️ and prayer for God's glory through art*