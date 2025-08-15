# Ecommercx - Shopify Dawn Theme

A customized version of Shopify's Dawn theme for modern e-commerce experiences.

## 🚀 Theme Overview

This project is built on Shopify's Dawn theme (v15.4.0), providing a solid foundation for creating professional e-commerce stores with modern design patterns and optimized performance.

## 📋 Prerequisites

- [Shopify CLI](https://shopify.dev/docs/themes/tools/cli/install)
- Node.js (v14 or higher)
- Git
- A Shopify store (development or production)

## 🛠️ Development Setup

### 1. Clone the Repository
```bash
git clone https://github.com/SaqlainMustafa/ecommercx-test.git
cd ecommercx-test
```

### 2. Install Shopify CLI
```bash
npm install -g @shopify/cli @shopify/theme
```

### 3. Connect to Your Shopify Store
```bash
shopify theme dev
```

### 4. Start Development Server
```bash
shopify theme dev --store=your-store-name.myshopify.com
```

## 🎨 Theme Features

- **Responsive Design**: Mobile-first approach with optimized layouts
- **Performance Optimized**: Fast loading with efficient asset management
- **Customizable**: Extensive theme settings for easy customization
- **Modern Components**: Reusable and modular component architecture
- **SEO Friendly**: Built-in SEO optimizations and structured data

## 📁 Project Structure

```
├── assets/          # CSS, JS, and image files
├── config/          # Theme settings and configuration
├── layout/          # Theme layout templates
├── locales/         # Translation files
├── sections/        # Reusable page sections
├── snippets/        # Small reusable components
└── templates/       # Page templates
```

## 🔧 Customization

### Theme Settings
Access theme customization through:
1. Shopify Admin → Online Store → Themes → Customize
2. Or modify `config/settings_schema.json` for advanced settings

### Adding Custom Sections
1. Create new section files in `/sections/`
2. Add corresponding CSS in `/assets/`
3. Register sections in theme settings if needed

## 📱 Responsive Breakpoints

- Mobile: `< 750px`
- Tablet: `750px - 989px`
- Desktop: `≥ 990px`

## 🚀 Deployment

### To Development Theme
```bash
shopify theme push --development
```

### To Live Theme
```bash
shopify theme push --live
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is based on Shopify's Dawn theme and follows Shopify's licensing terms.

## 🆘 Support

For theme-related issues:
- [Shopify Theme Documentation](https://shopify.dev/docs/themes)
- [Dawn Theme Repository](https://github.com/Shopify/dawn)

---

**Note**: This theme is designed for professional e-commerce development. Always test changes in a development environment before deploying to production. 