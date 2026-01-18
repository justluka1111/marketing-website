# Digital Agency Marketing Website

A production-ready, SEO-optimized static marketing website built with AstroJS. This project demonstrates modern web development practices, responsive design, and comprehensive SEO implementation.

## 🚀 Features

- **Multi-page website**: Home, Services, About, Contact pages
- **Fully responsive**: Mobile-first design that works on all devices
- **SEO optimized**: Comprehensive meta tags, Open Graph, and semantic HTML
- **Fast performance**: Minimal CSS, optimized assets, no unnecessary JavaScript
- **Professional design**: Clean, modern agency-style layout
- **Accessibility**: Semantic HTML and proper ARIA labels

## 🛠️ Tech Stack

- **Framework**: AstroJS
- **Styling**: CSS3 with mobile-first approach
- **Typography**: Inter font family
- **Build Tool**: Vite (via Astro)

## 📋 SEO Checklist

### ✅ Completed

- [x] Semantic HTML structure (header, nav, main, section, article, footer)
- [x] Proper title tags on all pages
- [x] Meta descriptions on all pages
- [x] Open Graph tags (og:title, og:description, og:image, og:type)
- [x] Twitter Card meta tags
- [x] Mobile-friendly viewport meta tag
- [x] Descriptive alt text for images (when applicable)
- [x] Clean URL structure
- [x] Fast loading times (minimal CSS, optimized fonts)
- [x] Responsive design (mobile-first)
- [x] No unnecessary JavaScript
- [x] Proper heading hierarchy (H1, H2, H3)
- [x] Descriptive link text
- [x] Sitemap-friendly structure

### 🔄 Additional Recommendations

- [ ] Submit sitemap to Google Search Console
- [ ] Set up Google Analytics
- [ ] Add structured data (JSON-LD) for business information
- [ ] Implement core web vitals monitoring
- [ ] Add breadcrumb navigation for better UX
- [ ] Consider adding a blog section for content marketing

## 🏃‍♂️ Running the Project

### Prerequisites

- Node.js (v16 or higher)
- npm

### Installation

```bash
# Install dependencies
npm install
```

### Development

```bash
# Start development server
npm run dev
```

The site will be available at `http://localhost:4321`

### Build for Production

```bash
# Build the project
npm run build

# Preview production build
npm run preview
```

## 📊 Lighthouse Audit

Lighthouse is an open-source tool from Google that audits web pages for performance, accessibility, SEO, and more.

### How to Run Lighthouse

#### Option 1: Chrome DevTools

1. Open Chrome browser
2. Navigate to your website (http://localhost:4321 in dev mode)
3. Open DevTools (F12 or right-click > Inspect)
4. Go to the "Lighthouse" tab
5. Click "Generate report"
6. Select categories: Performance, Accessibility, Best Practices, SEO
7. Click "Generate report"

#### Option 2: Chrome Extension

1. Install the [Lighthouse Chrome Extension](https://chrome.google.com/webstore/detail/lighthouse/blipmdconlkpinefehnmjammfjpmpbjk)
2. Navigate to your website
3. Click the Lighthouse icon in the toolbar
4. Click "Generate report"

#### Option 3: Command Line (requires Node.js)

```bash
# Install Lighthouse globally
npm install -g lighthouse

# Run audit
lighthouse http://localhost:4321 --output html --output-path ./lighthouse-report.html
```

### Expected Scores (Production Ready)

- **Performance**: 90+
- **Accessibility**: 95+
- **Best Practices**: 95+
- **SEO**: 100
- **PWA**: N/A (static site)

### Lighthouse Score Screenshots

_Place your Lighthouse audit screenshots here after running the audit:_

#### Performance

![Performance Score](./lighthouse-performance.png)

#### Accessibility

![Accessibility Score](./lighthouse-accessibility.png)

#### Best Practices

![Best Practices Score](./lighthouse-best-practices.png)

#### SEO

![SEO Score](./lighthouse-seo.png)

## 📁 Project Structure

```
/
├── public/
│   └── favicon.svg
├── src/
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── index.astro      # Home page
│   │   ├── services.astro   # Services page
│   │   ├── about.astro      # About page
│   │   └── contact.astro    # Contact page
│   └── styles/
│       └── global.css       # Global styles
├── astro.config.mjs
├── package.json
├── tsconfig.json
└── README.md
```

## 🎨 Design System

### Colors

- Primary: #2563eb (Blue)
- Text: #333333 (Dark Gray)
- Background: #ffffff (White)
- Accent: #f9fafb (Light Gray)

### Typography

- Font Family: Inter
- Headings: 700 weight
- Body: 400 weight
- Line Height: 1.6

### Spacing

- Section Padding: 4rem (top/bottom), 1rem (left/right)
- Component Spacing: 1rem base unit
- Mobile adjustments: Responsive scaling

## 🚀 Deployment

### Netlify (Recommended)

1. Connect your GitHub repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Deploy!

### Vercel

1. Connect your GitHub repository to Vercel
2. Vercel will auto-detect AstroJS
3. Deploy!

### Other Platforms

The built files in the `dist` folder can be deployed to any static hosting service.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run Lighthouse audits to ensure quality
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Contact

For questions or inquiries about this project, please visit our [contact page](./contact).
