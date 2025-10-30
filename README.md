# Demo E-Commerce Site

A professionally optimized e-commerce demonstration site built with Hugo and the Hargo theme, featuring advanced performance optimization, security hardening, and SEO enhancements.

Part of Matthew Jamison's portfolio showcasing modern e-commerce functionality and best practices.

## Tech Stack

- **Static Site Generator**: Hugo (v0.87.0+)
- **Theme**: Hargo Hugo E-Commerce Theme (GetHugoThemes)
- **Deployment**: Cloudflare Pages
- **Shopping Cart**: Snipcart integration
- **Styling**: Bootstrap + SCSS

## Features

### Core Functionality
- Responsive product catalog with variants
- Shopping cart integration (Snipcart)
- Product search and filtering
- Blog section for content marketing
- Contact and FAQ pages
- Customer testimonials section

### Performance Optimizations
- Native lazy loading on all images
- Automatic WebP image conversion
- Image quality optimization (80%)
- CSS/JS minification and cache busting
- Preconnect directives for external resources
- Optimized asset loading order

### Security Features
- Content Security Policy (CSP) headers
- Security headers for frame, XSS, and content-type protection
- Referrer policy enforcement
- Permissions policy for sensitive APIs
- HTTPS enforcement
- Safe form handling with Formspree

### SEO Enhancements
- Open Graph metadata for social sharing
- Twitter Card integration
- Schema.org JSON-LD structured data
- Product schema with brand information
- Automatic sitemap generation
- Canonical URL tags
- Robots.txt with sitemap reference
- Meta description support

## Project Structure

```
.
├── config/
│   └── _default/
│       ├── hugo.toml          # Hugo configuration
│       ├── menus.en.toml      # Navigation menus
│       └── module.toml        # Hugo modules
├── content/
│   ├── products/              # Product pages
│   ├── blog/                  # Blog posts
│   ├── contact/               # Contact page
│   ├── faq/                   # FAQ section
│   └── terms-conditions/      # Legal pages
├── data/
│   └── homepage.yml           # Homepage sections
├── layouts/
│   ├── products/              # Product templates
│   ├── partials/              # Reusable components
│   └── _default/              # Default layouts
├── assets/
│   ├── images/                # Images (auto-optimized)
│   │   ├── products/
│   │   ├── blog/
│   │   └── clients/
│   └── scss/
├── static/
│   ├── _headers               # Cloudflare security headers
│   ├── robots.txt             # SEO robots directive
│   └── plugins/               # Third-party scripts
└── themes/
    └── hargo/                 # E-commerce theme
```

## Quick Start

### Prerequisites
- Hugo 0.87.0 or higher: `hugo version`
- Go 1.16+: `go version`

### Installation

1. Clone and initialize:
```bash
git clone <repository>
cd demo-ecommerce
hugo mod get -u
```

2. Development server:
```bash
hugo server
# Visit http://localhost:1313
```

3. Production build:
```bash
hugo --gc --minify
# Output in /public directory
```

## Configuration

### Core Settings (`config/_default/hugo.toml`)

```toml
baseURL = "https://demo-ecommerce.pages.dev/"
languageCode = "en"
title = "E-commerce Demo - Matthew Jamison"
theme = "hargo"
timeZone = "America/Chicago"
```

### Image Optimization

Configured in `hugo.toml`:
```toml
[imaging]
quality = 80                    # JPEG/WebP quality
resampleFilter = "lanczos"      # High-quality resampling

[caches.images]
maxAge = "720h"                 # 30-day cache
```

### Snipcart Integration

1. Get API key at https://snipcart.com
2. Add to `config/_default/hugo.toml`:
```toml
snipcartApiKey = "your-api-key"
```

Products automatically include cart buttons with:
- Item ID, name, price, image, URL, and description
- Automatic Snipcart initialization
- Shopping cart UI integration

### Analytics

Google Analytics configured in `hugo.toml`:
```toml
googleAnalyticsID = "UA-XXXXXXXXX-X"
```

## Content Management

### Adding Products

Create `content/products/product-name.md`:

```markdown
---
title: "Product Name"
description: "Short product description"
price: "99.99"
priceBefore: "129.99"    # Optional: shows sale price
productID: "unique-sku"
type: "products"
images:
  - image: "images/products/photo1.png"
  - image: "images/products/photo2.png"
---

**Full product description** in markdown...

Features, specifications, usage instructions.
```

**Image Guidelines:**
- Place in `assets/images/products/`
- Recommended: 400x400px or larger
- Formats: PNG or JPEG (auto-converted to WebP)
- Alt text: Auto-generated from product title
- Lazy loading: Automatic via template

### Adding Blog Posts

Create `content/blog/post-title.md`:

```markdown
---
title: "Blog Post Title"
date: 2024-10-29
description: "Post excerpt"
image: "images/blog/featured.jpg"
---

Post content in markdown...
```

### Homepage Configuration

Edit `data/homepage.yml` sections:
- **Banner**: Hero section with CTA
- **About**: Company/brand information
- **Materials**: Product features/materials
- **Products**: Featured product showcase
- **Testimonials**: Customer reviews
- **CTA**: Call-to-action sections

## Security & Headers

### Content Security Policy (`static/_headers`)

Allows:
- Scripts: Self, Snipcart CDN, jQuery, Bootstrap CDN
- Styles: Self, Google Fonts, Snipcart CDN, Bootstrap CDN
- Images: Self, HTTPS, data URIs
- Fonts: Google Fonts, data URIs

Blocks:
- Inline scripts (except for schema.org JSON-LD)
- Object/embed elements
- Unsafe iframes (except Snipcart)
- Unsafe-eval

### Additional Headers

- **X-Content-Type-Options**: nosniff (prevent MIME sniffing)
- **X-Frame-Options**: SAMEORIGIN (prevent clickjacking)
- **X-XSS-Protection**: 1; mode=block
- **Referrer-Policy**: strict-origin-when-cross-origin
- **Permissions-Policy**: Blocks geolocation, microphone, camera

## Performance Metrics

### Optimization Results

- **Image Lazy Loading**: All images defer loading until needed
- **Theme Size Reduction**: 2.4MB (exampleSite removed)
- **Cache Headers**: 1 year for versioned assets
- **Image Quality**: 80% JPEG/WebP (optimal quality/size)

### Build Performance

- **Development**: Instant hot-reload with Hugo server
- **Production**: Minified CSS/JS with cache busting
- **Asset Pipeline**: Automatic SCSS compilation and optimization

## Deployment

### Cloudflare Pages (Recommended)

1. Connect GitHub repository
2. Build settings:
   - **Framework**: Hugo
   - **Build command**: `hugo --gc --minify`
   - **Build output directory**: `public`
3. Environment variables:
   - `HUGO_VERSION`: 0.87.0 (or higher)

Cloudflare Pages automatically:
- Uses `_headers` file for security headers
- Compresses assets (gzip/Brotli)
- Caches static assets globally
- Provides HTTPS/HTTP2/HTTP3

### GitHub Pages

For GitHub Pages:
1. Update `baseURL` to your GitHub Pages URL
2. Use GitHub Actions workflow to build and deploy
3. Push `public/` directory to `gh-pages` branch

## Maintenance

### Regular Updates

```bash
# Update Hugo modules
hugo mod get -u

# Check Hugo version
hugo version

# Run local tests
hugo server --buildDrafts
```

### Content Updates

- **Products**: Edit `content/products/`
- **Blog**: Edit `content/blog/`
- **Homepage**: Edit `data/homepage.yml`
- **Site-wide Settings**: Edit `config/_default/hugo.toml`

### Performance Monitoring

1. Check Page Speed Insights:
   - Mobile: https://pagespeed.web.dev/?url=https://demo-ecommerce.pages.dev
   - Desktop metrics
2. Monitor Cloudflare Analytics
3. Review Security headers in browser DevTools

## Troubleshooting

### Module Errors
```bash
rm go.sum
hugo mod get -u
```

### Build Issues
```bash
# Clear cache
rm -rf resources/_gen

# Rebuild
hugo --gc --minify
```

### Images Not Displaying
- Check path in content (use `images/filename.png`)
- Verify file exists in `assets/images/`
- Use relative paths without leading slash
- Test locally: `hugo server`

## Git Management

Using Jujutsu for version control:

```bash
# View changes
jj status

# Create commit
jj commit -m "message"

# View history
jj log
```

Standard git also works:
```bash
git add .
git commit -m "message"
git push
```

## Links & Resources

- **Portfolio**: https://matthewjamison.dev
- **GitHub**: https://github.com/MatthewJamisonJS
- **Hugo Docs**: https://gohugo.io
- **Snipcart Docs**: https://docs.snipcart.com/
- **Cloudflare Pages**: https://pages.cloudflare.com/

## License

This project uses the Hargo Hugo Theme by GetHugoThemes.
See theme LICENSE file for terms and conditions.

## Version History

- **v2.0** - Optimizations (2024-10-29)
  - Added lazy loading to all images
  - Created reusable image partial with alt text support
  - Enhanced .gitignore with comprehensive patterns
  - Removed theme exampleSite (2.4MB reduction)
  - Verified security headers and SEO configuration
  - Updated documentation with setup and deployment guides

- **v1.0** - Initial setup
  - Hugo site with Hargo e-commerce theme
  - Product catalog and shopping integration
  - Basic content structure
