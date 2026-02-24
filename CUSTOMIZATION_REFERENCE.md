# 🎯 Quick Customization Reference

## Personal Information to Update

### 1. Name & Title (Hero Section)
```html
Line ~52: <h1 class="hero-name">Dharshini Chinnadurai</h1>
Line ~53: <h2 class="hero-title">Full Stack Developer | BE CSE (2027)</h2>
Line ~54: <p class="hero-tagline">Building Secure, Scalable & Smart Web Applications</p>
```

### 2. Social Links
```html
Line ~80: <a href="https://github.com/dharshini" target="_blank">
Line ~84: <a href="https://linkedin.com/in/dharshini" target="_blank">
```

### 3. Resume Download
```html
Line ~66: <a href="resume.pdf" class="btn btn-secondary" download>Download Resume</a>
```

### 4. About Section
```html
Lines 138-149: Update CGPA, graduation year, and specialization details
```

### 5. Contact Information
```html
Line ~706: <p><a href="tel:+919876543210">+91 98765 43210</a></p>
Line ~713: <p><a href="mailto:dharshini@email.com">dharshini@email.com</a></p>
Line ~720: <p><a href="https://github.com/dharshini" target="_blank">github.com/dharshini</a></p>
Line ~727: <p><a href="https://linkedin.com/in/dharshini" target="_blank">linkedin.com/in/dharshini</a></p>
```

## Skills Section Structure

### Technical Skills Grid
```html
Lines ~180-240: Edit skill items
Example:
<div class="skill-item glass-card">
    <div class="skill-icon">
        <i class="fab fa-python"></i>
    </div>
    <h4>Python</h4>
</div>
```

### To Add New Skill
1. Find the skills grid you want to edit
2. Copy a skill-item div
3. Change the icon class (Font Awesome)
4. Change the skill name

## Projects Section

### Add/Edit Featured Projects
```html
Lines ~315-405: Large featured project cards
Structure:
<div class="project-card glass-card large-card" data-category="category-name">
    <div class="project-image">...</div>
    <div class="project-content">...</div>
</div>
```

### Add/Edit Other Projects
```html
Lines ~440-520: Small project cards
Structure:
<div class="project-card glass-card small-card" data-category="category-name">
    ...
</div>
```

### Project Categories Available
- `all` - Shows in all filters
- `full-stack` - Full Stack Development
- `iot` - IoT Projects
- `security` - Security Projects

## Certifications & Activities

### Edit Certifications
```html
Lines ~620-680: Update certification details
Change: Card title, year, issuer, description
```

### Edit Activities
```html
Lines ~700-790: Update activities
Change: Activity icon, title, description
```

## Internships Section

### Timeline Entry Structure
```html
<div class="timeline-item">
    <div class="timeline-marker">
        <i class="fas fa-briefcase"></i>
    </div>
    <div class="timeline-content glass-card">
        <h3 class="timeline-title">Position</h3>
        <p class="timeline-company">Company Name</p>
        <p class="timeline-period">Time Period</p>
        <p class="timeline-description">Description</p>
        <div class="timeline-tags">
            <span class="tag">Technology</span>
        </div>
    </div>
</div>
```

## Color Customization

### Primary Colors (styles.css)
```css
Line ~5: --gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
Line ~6: --gradient-secondary: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
Line ~7: --accent-primary: #6366f1;
Line ~8: --accent-secondary: #ec4899;
```

### Light Mode
```css
Line ~10: --bg-primary: #ffffff;
Line ~11: --bg-secondary: #f8f9fa;
Line ~12: --text-primary: #1a1a1a;
Line ~13: --text-secondary: #666666;
```

### Dark Mode
```css
Line ~24: --bg-primary: #0f0f0f;
Line ~25: --bg-secondary: #1a1a1a;
Line ~26: --text-primary: #ffffff;
Line ~27: --text-secondary: #b0b0b0;
```

## Navigation Links

### Update Navigation Menu
```html
Lines ~42-61: Add or edit navigation links
Format:
<li><a href="#section-id" class="nav-link" data-section="section-id">Link Text</a></li>
```

The `data-section` attribute must match the section `id` for active highlighting to work.

## Form Validation (JavaScript)

### Customize Form Validation Rules
File: `script.js` Lines ~290-330
- Minimum name length: Currently 2 characters
- Minimum subject length: Currently 3 characters
- Minimum message length: Currently 10 characters
- Email validation: Uses regex pattern

### Customize Success/Error Messages
File: `script.js`
- Line ~325: Success message
- Line ~329: Error message

## Animation Customization

### Adjust Animation Speeds
File: `styles.css`
```css
Line ~35: --transition-fast: 0.2s cubic-bezier(0.4, 0, 0.2, 1);
Line ~36: --transition-base: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
Line ~37: --transition-slow: 0.5s cubic-bezier(0.4, 0, 0.2, 1);
```

### Adjust Hero Animation Speed
Look for `@keyframes float` and `@keyframes pulse` in styles.css

### Disable Animations
In styles.css, comment out or modify `@keyframes` rules

## Responsive Design

### Mobile Breakpoints
```css
Line ~1040: @media (max-width: 968px)  /* Tablet */
Line ~1065: @media (max-width: 768px)  /* Mobile menu */
Line ~1100: @media (max-width: 640px)  /* Small mobile */
```

To test: Use Chrome DevTools (F12) → Device Emulation

## Icon Changes

### Icon Library Used: Font Awesome 6.4.0

### Common Icons Reference:
```
<i class="fab fa-python"></i>       # Python
<i class="fab fa-java"></i>         # Java
<i class="fab fa-html5"></i>        # HTML
<i class="fas fa-database"></i>     # Database
<i class="fab fa-react"></i>        # React
<i class="fab fa-git-alt"></i>      # Git
<i class="fab fa-github"></i>       # GitHub
<i class="fab fa-linkedin"></i>     # LinkedIn
<i class="fas fa-graduation-cap"></i> # Education
<i class="fas fa-code"></i>         # Code
<i class="fas fa-briefcase"></i>    # Briefcase
<i class="fas fa-lock"></i>         # Security
<i class="fas fa-heartbeat"></i>    # Health
<i class="fas fa-book"></i>         # Library
<i class="fas fa-shield-alt"></i>   # Security
<i class="fas fa-robot"></i>        # AI
```

Find more at: https://fontawesome.com/icons

## Contact Form

### Form IDs (for JavaScript reference)
```html
Form: contactForm
Inputs: name, email, subject, message
Error displays: nameError, emailError, subjectError, messageError
Status: formStatus
```

### To Add Additional Fields:
1. Add `<input>` or `<textarea>` with new ID
2. Update validation function in script.js
3. Add error span with ID `{fieldName}Error`
4. Test form submission

## Browser Console Debugging

### View Console Errors
1. Press F12 to open DevTools
2. Click "Console" tab
3. Check for red error messages

### Common Checks:
- Check if stylesheet loads: `document.styleSheets`
- Check theme setting: `localStorage.getItem('theme')`
- Check saved form data: `localStorage.getItem('contactFormData')`
- Test functions: `themeToggle()`, `setupNavigation()`

## File Size Optimization

### Images
- avatar.png: Keep under 300KB
- Compress using: TinyPNG, ImageOptim, or similar
- Consider WebP format for smaller sizes

### CSS & JavaScript
- In production: Use minified versions
- Minify tools: cssnano, terser, uglify-js

### Overall Target
- Full page load: < 2 seconds on 4G
- Total assets: < 5 MB

## SEO Meta Tags

### Add to `<head>` section:
```html
<meta name="description" content="Your portfolio description">
<meta name="keywords" content="Full Stack Developer, Web Developer, etc">
<meta name="author" content="Your Name">
<meta property="og:title" content="Your Name - Portfolio">
<meta property="og:description" content="Description">
<meta property="og:image" content="image-url">
```

## Deployment Links Update

### GitHub Pages
- Set up free hosting at: https://pages.github.com
- Portfolio URL: https://username.github.io

### Netlify
- Drag and drop your portfolio folder
- Get instant live URL

### Custom Domain
- Purchase domain from GoDaddy, Namecheap, etc.
- Update DNS settings to point to hosting provider

## Testing Checklist

### Functionality
- [ ] All links work
- [ ] Form validates correctly
- [ ] Form submission works
- [ ] Dark/light mode toggles
- [ ] Mobile menu opens/closes
- [ ] Project filters work
- [ ] Scroll to sections works

### Design
- [ ] Colors look good in both modes
- [ ] Fonts are readable
- [ ] Spacing is consistent
- [ ] Images load properly
- [ ] No layout issues

### Performance
- [ ] Page loads in < 3 seconds
- [ ] Animations are smooth
- [ ] No console errors
- [ ] Mobile responsive

### Accessibility
- [ ] Can navigate with keyboard
- [ ] Focus indicators visible
- [ ] Color contrast adequate
- [ ] Form labels present

## Troubleshooting

### Issue: Images not loading
**Solution**: Check paths are correct, use relative paths (./image.png)

### Issue: Styles not applying
**Solution**: Clear cache (Ctrl+Shift+Delete), check CSS file link

### Issue: Dark mode not working
**Solution**: Check localStorage, clear browser data, reload page

### Issue: Form not working
**Solution**: Check browser console for errors, verify form IDs match

### Issue: Mobile layout broken
**Solution**: Check viewport meta tag, test in DevTools emulation

## Quick Links

- Portfolio main file: `index.html`
- Styling: `styles.css`
- JavaScript: `script.js`
- Documentation: `README.md`
- Setup guide: `SETUP_GUIDE.html`

## Support Resources

- Font Awesome Icons: https://fontawesome.com
- CSS Gradients: https://cssgradient.io
- Responsive Design: https://responsivedesign.is
- Web Accessibility: https://www.w3.org/WAI
- JavaScript Reference: https://developer.mozilla.org/js

---

**Remember**: Test thoroughly after any changes and keep your portfolio updated! 🚀
