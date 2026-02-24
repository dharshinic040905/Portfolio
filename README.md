# 🌟 Dharshini Chinnadurai - Premium Portfolio Website

A modern, premium, and visually impressive personal portfolio website built with **HTML, CSS, and Vanilla JavaScript**. Featuring soft pastel gradients, glassmorphism design, smooth animations, and a fully responsive layout.

## ✨ Features

### 🎨 Design Elements
- **Soft Pastel Gradients** - Beautiful, modern color schemes with purple, pink, and blue gradients
- **Glassmorphism Cards** - Frosted glass effect with backdrop blur for premium look
- **Smooth Scroll Animations** - Elements animate as they come into view
- **Interactive Hover Effects** - Engaging interactions on buttons, cards, and links
- **Fully Responsive Design** - Works seamlessly on mobile, tablet, and desktop
- **Dark/Light Mode Toggle** - Theme switcher with persistence using localStorage

### 🏗️ Sections

1. **Hero Section**
   - Personalized greeting with name and title
   - Call-to-action buttons (View Projects, Download Resume, Contact)
   - Social media links (GitHub, LinkedIn)
   - Animated avatar with gradient border
   - Scroll indicator animation

2. **About Section**
   - Education details (Degree, CGPA, graduation year)
   - Specialization areas
   - Expertise highlights
   - Personal passion statement

3. **Skills Section**
   - **Technical Skills**: Python, Java, HTML, CSS, MySQL, Spring Boot, ReactJS, DynamoDB, MongoDB
   - **Tools**: Git & GitHub, VS Code, Command Line
   - **Soft Skills**: Adaptability, Teamwork, Self-Motivation
   - Icon-based grid layout with hover animations

4. **Projects Section**
   - **Featured Projects** (Large cards):
     - Real-Time Wearable ECG & Heart Monitoring
     - Library Management System
     - Account Management System
   - **Other Projects** (Grid layout):
     - AI-Based Study Planner
     - Smart Network Traffic Defence
     - Context-Aware Data Leak Prevention
     - Mini Projects & Hackathons
   - Project filtering by category
   - GitHub and Demo links for each project

5. **Internships Section**
   - Timeline design layout
   - Experience details from:
     - YaazhTech Software Pvt Ltd
     - Sparkout Tech Solutions
   - Role descriptions and technologies used

6. **Certifications & Achievements**
   - Badge-style certification cards
   - Activities section with:
     - National Level Hackathon participation
     - MERN Stack Workshop
     - ZOHO Catalyst Bootcamp 2025
     - Coding Contest participation
     - Sports achievements

7. **Contact Section**
   - Contact information cards (Phone, Email, GitHub, LinkedIn)
   - Contact form with validation
   - Auto-save form data to localStorage
   - Success/error message handling

## 📦 Project Structure

```
portfolio/
├── index.html          # Main HTML file with complete structure
├── styles.css          # All CSS styles, animations, and responsive design
├── script.js           # JavaScript interactivity and animations
├── README.md           # This file
├── resume.pdf          # (Optional) Your resume file
└── avatar.png          # (Optional) Your profile picture
```

## 🚀 Quick Start

1. **Clone/Download the project**
   ```bash
   git clone <repository-url>
   cd portfolio
   ```

2. **Open in browser**
   - Simply double-click `index.html` to open in your default browser
   - Or use a live server for development:
     ```bash
     npx http-server
     # or
     python -m http.server 8000
     ```

3. **View the website**
   - Open `http://localhost:8000` (or the port shown)

## 🎨 Customization Guide

### Update Personal Information

**In `index.html`:**

1. **Hero Section** (Lines ~50-90)
   - Change name: `<h1 class="hero-name">Your Name</h1>`
   - Change title: `<h2 class="hero-title">Your Title | Degree</h2>`
   - Update tagline: `<p class="hero-tagline">Your tagline</p>`
   - Update social links: GitHub and LinkedIn URLs

2. **About Section** (Lines ~130-180)
   - Update CGPA, graduation year, education details
   - Modify specialization and expertise areas
   - Customize passion statement

3. **Skills Section** (Lines ~200-280)
   - Edit technical skills list
   - Update tools and platforms
   - Modify soft skills descriptions

4. **Projects Section** (Lines ~300-500)
   - Update project titles and descriptions
   - Change technologies used
   - Update GitHub and demo links
   - Add/remove project cards

5. **Internships Section** (Lines ~520-580)
   - Update company names and roles
   - Change internship descriptions
   - Add/remove internship entries

6. **Contact Section** (Lines ~700-750)
   - Update phone number
   - Change email address
   - Update GitHub and LinkedIn profiles

### Styling Customization

**In `styles.css`:**

1. **Color Scheme** (Lines ~1-20)
   - Modify CSS variables in `:root`
   - Primary gradient: `--gradient-primary`
   - Secondary gradient: `--gradient-secondary`
   - Text colors: `--text-primary`, `--text-secondary`

   Example:
   ```css
   :root {
       --gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
       --accent-primary: #6366f1;
       /* ... other colors ... */
   }
   ```

2. **Spacing & Sizing** (Lines ~25-40)
   - Adjust padding/margins via `--space-*` variables
   - Modify border-radius with `--radius-*` variables

3. **Animations** (Search for `@keyframes`)
   - Customize animation speeds and timings
   - Modify transform effects
   - Create new animations as needed

4. **Dark Mode Colors** (Lines ~43-50)
   - Update dark mode CSS variables
   - Test contrast ratios for accessibility

### Adding Your Profile Picture

1. Save your image as `avatar.png` in the portfolio folder
2. Or replace the placeholder image path in `index.html`:
   ```html
   <img src="path/to/your/image.jpg" alt="Your Name">
   ```

### Adding Your Resume

1. Save your resume as `resume.pdf` in the portfolio folder
2. Or update the download link in `index.html`:
   ```html
   <a href="path/to/your/resume.pdf" class="btn btn-secondary" download>Download Resume</a>
   ```

## 🔧 JavaScript Features

### Dark Mode Toggle
- Automatically saves preference to localStorage
- Persists across browser sessions
- Smooth theme transition

### Form Validation
- Real-time field validation
- Error message display
- Auto-save form data to localStorage
- Success/error notifications

### Navigation
- Smooth scrolling to sections
- Active section highlighting based on scroll position
- Mobile menu toggle
- Keyboard navigation support

### Animations
- Scroll-triggered fade-in animations
- Parallax effects on hero section
- Ripple effect on button clicks
- Particle background animation

### Project Filtering
- Filter by category (All, Full Stack, IoT, Security)
- Smooth animation on filter changes
- Active filter button highlighting

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 640px - 967px
- **Mobile**: Below 640px

The design adapts perfectly to all screen sizes with:
- Flexible grid layouts
- Touch-friendly button sizes
- Optimized font sizes
- Stacked navigation menu on mobile

## ♿ Accessibility Features

- Semantic HTML structure
- ARIA labels on interactive elements
- Color contrast ratios meet WCAG AA standards
- Keyboard navigation support
- Focus indicators on interactive elements
- Alt text for images

## 🔍 SEO Optimization

- Meta tags for social sharing
- Semantic HTML structure
- Descriptive page titles
- Open Graph tags (can be added)
- Structured data support

## 🌐 Deployment

### Deploy to GitHub Pages

1. Create a GitHub repository named `<username>.github.io`
2. Push your portfolio files to the repository
3. Your site will be live at `https://<username>.github.io`

### Deploy to Other Platforms

**Netlify:**
1. Drag and drop the folder to Netlify
2. Or connect your GitHub repository

**Vercel:**
1. Import your GitHub repository
2. Deploy with one click

**Traditional Hosting:**
1. Upload all files via FTP
2. Ensure proper file permissions
3. Test on live server

## 📊 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎯 Performance Tips

1. **Optimize Images**
   - Compress avatar image
   - Use modern formats (WebP)
   - Implement lazy loading

2. **Minification**
   - Minify CSS and JavaScript in production
   - Use build tools like Webpack or Parcel

3. **Caching**
   - Enable browser caching headers
   - Use Service Workers for offline support

## 📝 License

This portfolio template is free to use and modify for personal use.

## 🤝 Contributing

Feel free to customize and improve this portfolio template!

## 💡 Tips for Best Results

1. **Keep Content Updated**
   - Regularly update projects and achievements
   - Keep skills section current
   - Update contact information

2. **Use High-Quality Images**
   - Professional profile photo
   - Clear project screenshots
   - Consistent branding

3. **Personalize the Design**
   - Adjust colors to match your brand
   - Add your own content and examples
   - Consider your target audience

4. **Regular Testing**
   - Test on multiple devices
   - Verify all links work
   - Check form functionality
   - Test dark mode thoroughly

## 📞 Support & Contact

For questions or issues with the template:
- Check the code comments for explanations
- Review the HTML structure
- Inspect CSS for styling details
- Debug JavaScript in browser console

## 🎉 Conclusion

Congratulations! You now have a premium, modern portfolio website. Make it uniquely yours by:
- Adding your personal touch
- Sharing your projects and achievements
- Keeping it updated regularly
- Sharing it with potential employers and collaborators

Good luck with your portfolio! 🚀

---

**Last Updated**: February 24, 2026
**Version**: 1.0
