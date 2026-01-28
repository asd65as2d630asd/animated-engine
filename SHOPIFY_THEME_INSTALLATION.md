# Shopify Theme Installation Guide

## Premium Refurbished Electronics Theme
**Product:** HP LaserJet Pro MFP 3301fdw Printer - $229.99 (Certified Refurbished)

---

## Quick Start

### Step 1: Prepare the Theme Package

The theme is located in the `shopify-theme/` directory. You'll need to create a ZIP file to upload to Shopify.

**On macOS/Linux:**
```bash
cd shopify-theme
zip -r ../premium-refurbished-theme.zip .
```

**On Windows:**
1. Open the `shopify-theme` folder
2. Select all files and folders inside
3. Right-click > Send to > Compressed (zipped) folder
4. Name it `premium-refurbished-theme.zip`

### Step 2: Upload to Shopify

1. **Log into your Shopify admin** at `yourstore.myshopify.com/admin`

2. **Navigate to Themes**
   - Click `Online Store` in the left sidebar
   - Click `Themes`

3. **Upload the theme**
   - Scroll down to the "Theme library" section
   - Click `Add theme` button
   - Select `Upload zip file`
   - Choose your `premium-refurbished-theme.zip` file
   - Click `Upload`

4. **Wait for installation**
   - Shopify will process and install your theme
   - This usually takes 30-60 seconds

5. **Preview the theme**
   - Once uploaded, click the `Actions` dropdown
   - Select `Preview` to see the theme before publishing

6. **Publish when ready**
   - If satisfied with the preview, click `Actions` > `Publish`
   - Your new theme is now live!

---

## Post-Installation Setup

### Essential Customizations

#### 1. Add Your Product

**Create the Product:**
1. Go to `Products` > `Add product`
2. Set the following:
   - **Title:** HP LaserJet Pro MFP 3301fdw
   - **Price:** $229.99
   - **Compare at price:** $449.99
   - **Product handle:** `hp-laserjet-pro-mfp-3301fdw` (set in URL handle)
   - **Description:** Add detailed product description
3. Upload product images (recommended: 1600x1200px or larger)
4. Save the product

#### 2. Upload Product Images

**For best results, prepare these images:**

1. **Hero Image** (main product shot)
   - Size: 1600x1200px minimum
   - High quality, professional look
   - Clean background

2. **Gallery Images** (4 total recommended)
   - Front view
   - Side/angle view
   - Detail shots (control panel, paper tray)
   - Included accessories

3. **Where to upload:**
   - In theme customizer: `Online Store` > `Themes` > `Customize`
   - Each section has image upload options

#### 3. Customize Theme Content

**Access the Theme Editor:**
- Go to `Online Store` > `Themes`
- Click `Customize` on your active theme

**Key Sections to Update:**

**A. Announcement Bar**
- Update promotional message
- Change background/text colors
- Toggle on/off

**B. Header**
- Upload your logo (recommended: 200x60px)
- Or set logo text
- Update navigation links

**C. Hero Section**
- Upload hero image
- Edit title and subtitle
- Set pricing
- Customize CTA button text and link
- Update trust signals

**D. Product Showcase**
- Upload 4 product images
- Edit product description
- Update 5 key highlights:
  - Print Speed
  - Connectivity
  - Paper Capacity
  - Features
  - Print Resolution

**E. Features & Specifications**
- Review and update technical specs
- Modify "What's Included" items

**F. Trust & Warranty**
- Customize warranty details
- Update refurbishment process
- Edit trust feature descriptions

**G. Value Comparison**
- Confirm pricing (new vs refurbished)
- Update savings calculations
- Customize messaging

**H. Testimonials**
- Add real customer testimonials (when available)
- Update statistics
- Toggle testimonials on/off individually

**I. FAQ**
- Review questions and answers
- Add/remove FAQ items as needed
- Update contact support link

**J. Final CTA**
- Update stock indicator
- Customize pricing message
- Set CTA button links

**K. Footer**
- Add footer content for 3 columns
- Set up footer navigation links
- Update social media links

#### 4. Configure Theme Settings

**Access Theme Settings:**
- In the theme customizer, click `Theme settings` at the bottom left

**Colors:**
- Primary color (default: #1e3a8a - Navy Blue)
- Primary dark (default: #1e40af)
- Secondary color (default: #10b981 - Green)
- Text colors
- Background colors

**Typography:**
- Heading font
- Body font
- Both default to 'Assistant' - change if desired

**Branding:**
- Upload favicon (32x32px recommended)

---

## Advanced Customization

### Modifying Colors

**Via Theme Customizer:**
1. Go to `Theme settings` > `Colors`
2. Click on any color box
3. Choose a new color
4. Click `Save`

**Via Code (for developers):**
1. Go to `Online Store` > `Themes` > `Actions` > `Edit code`
2. Open `config/settings_schema.json`
3. Modify default color values
4. Save changes

### Adding More FAQ Questions

1. Go to `Online Store` > `Themes` > `Actions` > `Edit code`
2. Open `sections/faq.liquid`
3. Copy an existing accordion item
4. Paste it and update the question/answer
5. Save the file

### Changing Section Order

1. In the theme customizer
2. Click on any section
3. Drag and drop to reorder
4. Click `Save`

---

## Content Guidelines

### Product Photography Best Practices

1. **Use high-resolution images** (at least 1200x1200px)
2. **Consistent lighting** across all photos
3. **Clean, professional backgrounds** (white or light gray)
4. **Show multiple angles** and important details
5. **Include scale references** when possible
6. **Optimize file size** (compress images before upload)
   - Recommended tool: TinyPNG or Squoosh

### Writing Product Descriptions

**Focus on:**
- Key benefits (not just features)
- Use cases and applications
- What makes refurbished a smart choice
- Trust signals (warranty, testing, quality)
- Clear, scannable bullet points

**Example structure:**
```
[Opening paragraph - main benefit]

Key Features:
• Feature 1 with benefit
• Feature 2 with benefit
• Feature 3 with benefit

Perfect for:
• Use case 1
• Use case 2
• Use case 3

What You Get:
• Item 1
• Item 2
• Item 3
```

### SEO Optimization

1. **Product Title:** Include brand, model, and "Certified Refurbished"
2. **Meta Description:** 150-160 characters highlighting value proposition
3. **Alt Text:** Descriptive text for all images
4. **URL Handles:** Keep clean and keyword-rich

---

## Troubleshooting

### Common Issues

**Issue: Theme won't upload**
- **Solution:** Ensure ZIP file is under 50MB
- Remove README.md or compress images
- Check that all required files are present

**Issue: Images not displaying**
- **Solution:** 
  - Check file paths in theme customizer
  - Ensure images are properly uploaded
  - Clear browser cache
  - Verify image formats (JPG, PNG, WebP)

**Issue: Sections not showing**
- **Solution:**
  - Verify section is added to template
  - Check visibility settings in customizer
  - Ensure content fields are filled

**Issue: Colors not changing**
- **Solution:**
  - Clear browser cache
  - Save theme settings again
  - Check for conflicting CSS from apps

**Issue: JavaScript features not working**
- **Solution:**
  - Check browser console for errors
  - Ensure `global.js` is loading
  - Disable conflicting Shopify apps temporarily

### Getting Help

**Check these first:**
1. Theme README.md file
2. Shopify theme documentation
3. Browser developer console for errors

**For theme-specific support:**
- Review the documentation in `shopify-theme/README.md`
- Check section-specific schema settings
- Verify all required content is added

---

## Performance Optimization

### Image Optimization

**Before uploading images:**
1. Resize to appropriate dimensions
2. Compress using tools like:
   - TinyPNG (https://tinypng.com)
   - Squoosh (https://squoosh.app)
   - ImageOptim (macOS)
3. Use WebP format when possible
4. Target file sizes:
   - Hero images: < 200KB
   - Gallery images: < 150KB
   - Thumbnails: < 50KB

### Speed Tips

1. **Minimize installed apps** - Each app adds code
2. **Use Shopify's image CDN** - Automatic optimization
3. **Enable lazy loading** - Built into theme
4. **Test regularly** - Use Google PageSpeed Insights
5. **Monitor Core Web Vitals** - Keep scores in "Good" range

---

## Mobile Optimization

The theme is fully responsive and mobile-optimized out of the box.

**Test on actual devices:**
- iOS Safari
- Chrome Mobile (Android)
- Various screen sizes

**Mobile-specific considerations:**
- Touch targets are properly sized
- Text is readable without zooming
- Images scale appropriately
- Navigation is thumb-friendly

---

## Browser Support

**Fully supported:**
- Chrome (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- Edge (last 2 versions)
- iOS Safari
- Chrome Mobile

**Partial support:**
- Internet Explorer 11 (basic functionality)

---

## Maintenance

### Regular Updates

**Monthly:**
- Review and update product information
- Check for broken links
- Update testimonials with new reviews
- Refresh FAQ based on customer questions

**Quarterly:**
- Review analytics and optimize based on data
- Update promotional messaging
- Refresh product photography if needed
- Test on new devices/browsers

### Backup

**Before making changes:**
1. Go to `Online Store` > `Themes`
2. Click `Actions` > `Duplicate` on your active theme
3. Keep the backup while testing changes
4. Delete old backups to stay organized

---

## Success Checklist

After installation, ensure:

- [ ] Theme uploaded and activated
- [ ] Product created with correct handle
- [ ] All product images uploaded
- [ ] Hero section customized
- [ ] Product showcase updated
- [ ] Specifications reviewed and accurate
- [ ] Trust signals personalized
- [ ] Pricing confirmed (new vs refurbished)
- [ ] Testimonials added (or prepared)
- [ ] FAQ reviewed and updated
- [ ] Footer links working
- [ ] Contact information added
- [ ] Test purchase completed
- [ ] Mobile view tested
- [ ] SEO settings configured
- [ ] Analytics installed
- [ ] Shipping rates set
- [ ] Payment methods configured
- [ ] Legal pages created (Privacy, Terms, etc.)

---

## Additional Resources

**Shopify Documentation:**
- Theme customization: https://help.shopify.com/en/manual/online-store/themes
- Product setup: https://help.shopify.com/en/manual/products
- SEO best practices: https://help.shopify.com/en/manual/promoting-marketing/seo

**Recommended Tools:**
- Image compression: TinyPNG, Squoosh
- Color picker: Coolors.co
- Font pairing: FontPair.co
- Page speed: PageSpeed Insights
- Mobile testing: BrowserStack

---

## Support & Contact

For theme-specific questions, refer to:
1. `shopify-theme/README.md` - Detailed documentation
2. Code comments in theme files
3. Shopify Community Forums

**Theme Version:** 1.0.0
**Last Updated:** January 2025

---

**Good luck with your refurbished electronics store! 🎉**
