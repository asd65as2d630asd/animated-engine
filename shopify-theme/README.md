# Premium Refurbished Electronics Shopify Theme

A professional, trustworthy Shopify theme specifically designed for single-product certified refurbished electronics stores.

## Product Focus
This theme is optimized for the **HP LaserJet Pro MFP 3301fdw Printer** at **$229.99** (Certified Refurbished).

## Features

### Core Sections
1. **Hero Section** - Large product image with main value proposition and CTA
2. **Product Showcase** - Image gallery with multiple product angles and key highlights
3. **Features & Specifications** - Complete technical specifications in an organized format
4. **Trust & Warranty** - Certification badges, refurbishment process, and warranty details
5. **Value Comparison** - Shows savings vs. new product pricing
6. **Testimonials** - Customer reviews with ratings and verification badges
7. **FAQ** - Expandable accordion for common questions
8. **Final CTA** - Conversion-focused call-to-action section

### Design Features
- **Responsive Design**: Mobile-first approach, optimized for all screen sizes
- **Professional Color Scheme**: Navy blue (#1e3a8a) and green (#10b981) for trust and value
- **Modern Typography**: Clean, readable fonts with proper hierarchy
- **Smooth Animations**: Subtle fade-ins and hover effects
- **Fast Loading**: Optimized CSS and JavaScript, lazy loading images

### Technical Features
- **Custom Web Components**: ProductForm, AccordionElement, ImageGallery
- **SEO Optimized**: Proper meta tags, semantic HTML, structured data
- **Accessible**: ARIA labels, keyboard navigation, screen reader support
- **Theme Customizer**: Easy color and font customization via Shopify admin

## Installation

1. **Zip the theme files**:
   ```bash
   cd shopify-theme
   zip -r premium-refurbished-theme.zip .
   ```

2. **Upload to Shopify**:
   - Log into your Shopify admin
   - Go to Online Store > Themes
   - Click "Add theme" > "Upload zip file"
   - Select the `premium-refurbished-theme.zip` file
   - Click "Upload"

3. **Customize the theme**:
   - Click "Customize" on your new theme
   - Add your product images
   - Update text content
   - Adjust colors and fonts

## Customization Guide

### Colors
Navigate to **Theme Settings > Colors** to customize:
- **Primary Color**: Main brand color (buttons, links, accents)
- **Primary Dark**: Hover states and emphasis
- **Secondary Color**: Success states and highlights
- **Text Colors**: Main and light text colors
- **Background Colors**: Page background, cards, and borders

### Typography
Go to **Theme Settings > Typography** to change:
- **Heading Font**: Used for titles and headings
- **Body Font**: Used for paragraphs and body text

### Sections

#### Hero Section
- Upload hero image (recommended: 1600x1200px)
- Edit title, subtitle, and price
- Customize badge text and trust signals
- Set CTA button text and URL

#### Product Showcase
- Add up to 4 product images (recommended: 1200x1200px each)
- Edit product description
- Update 5 key highlights with labels and values

#### Features & Specifications
- Section displays technical specs in organized cards
- Edit "What's Included" items as needed

#### Trust & Warranty
- Customize warranty coverage details
- Edit refurbishment process steps
- Update trust signal text

#### Value Comparison
- Set new product price vs. refurbished price
- Customize savings messaging

#### Testimonials
- Add/edit up to 3 customer testimonials
- Update customer satisfaction statistics
- Toggle individual testimonials on/off

#### FAQ
- Each question/answer is fully editable
- Accordion auto-collapses other items when one is opened
- Add "Contact Support" link

#### Final CTA
- Edit pricing and promotional messaging
- Toggle stock indicator
- Customize button text and links

### Adding Product Images
For best results:
- **Hero/Main Images**: 1600x1200px or larger
- **Gallery Thumbnails**: 800x800px minimum
- **Format**: JPG or PNG
- **Optimization**: Compress images before upload (recommended: TinyPNG or Squoosh)

### Navigation Links
Update header navigation in **Sections > Header**:
- Toggle navigation items on/off
- Set product handle for "Product Details" link
- Links to FAQ, Warranty, and About sections use anchor IDs

### Footer
Configure footer in **Sections > Footer**:
- Edit 3 column titles and content
- Add up to 8 footer links
- Toggle payment icons display
- Copyright year updates automatically

## File Structure

```
shopify-theme/
├── assets/
│   ├── theme.css          # Main stylesheet
│   └── global.js          # Global JavaScript
├── config/
│   ├── settings_schema.json   # Theme customization options
│   └── settings_data.json     # Default theme settings
├── layout/
│   └── theme.liquid       # Main layout file
├── locales/
│   └── en.default.json    # English translations
├── sections/
│   ├── announcement-bar.liquid
│   ├── header.liquid
│   ├── footer.liquid
│   ├── hero.liquid
│   ├── product-showcase.liquid
│   ├── features-specs.liquid
│   ├── trust-warranty.liquid
│   ├── value-comparison.liquid
│   ├── testimonials.liquid
│   ├── faq.liquid
│   └── final-cta.liquid
├── snippets/
│   └── meta-tags.liquid   # SEO meta tags
├── templates/
│   ├── index.liquid       # Homepage template
│   └── product.liquid     # Product page template
└── README.md
```

## Browser Support
- Chrome (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- Edge (last 2 versions)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance
- **Lighthouse Score Target**: 90+ on all metrics
- **Image Optimization**: Use WebP format when possible
- **CSS**: Critical CSS inlined, rest loaded async
- **JavaScript**: Deferred loading, custom elements for modularity

## Accessibility
- **WCAG 2.1 Level AA** compliant
- Keyboard navigation support
- Screen reader friendly
- Proper heading hierarchy
- Alt text for all images
- Focus indicators for interactive elements

## SEO Features
- Semantic HTML5 structure
- Open Graph meta tags
- Twitter Card support
- Structured data ready
- Clean, readable URLs
- Mobile-friendly design

## Support & Troubleshooting

### Common Issues

**Images not displaying:**
- Ensure images are uploaded to Shopify
- Check file paths in theme customizer
- Verify image file formats (JPG, PNG, WebP)

**Sections not showing:**
- Verify section is added to template
- Check visibility settings in theme customizer
- Ensure content is not hidden

**Styling issues:**
- Clear browser cache
- Check for CSS conflicts with apps
- Verify theme settings are saved

**JavaScript not working:**
- Check browser console for errors
- Ensure global.js is loaded
- Verify custom elements are defined

## Best Practices

### Content
- Use high-quality product images
- Write detailed, benefit-focused descriptions
- Include real customer testimonials when available
- Update FAQ based on actual customer questions

### Design
- Maintain consistent branding colors
- Use professional product photography
- Keep text concise and scannable
- Highlight trust signals prominently

### Performance
- Optimize all images before upload
- Minimize use of heavy apps
- Test on real mobile devices
- Monitor Core Web Vitals

## Version History

### v1.0.0 (Current)
- Initial release
- Single-product focus theme
- 8 customizable sections
- Full responsive design
- Accessibility compliant
- SEO optimized

## Credits
Built specifically for certified refurbished electronics stores with focus on trust, value, and conversion.

## License
Proprietary - Custom theme for specific use case
