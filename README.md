# Resume Web Template

A modern, responsive résumé website template built with HTML, CSS, and JavaScript. Features a clean, professional design with smooth animations, dark mode toggle, and mobile-friendly layout.

## 🌟 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with smooth animations
- **Dark Mode**: Built-in theme toggle with persistent user preference
- **Interactive Elements**: Hover effects, smooth scrolling, and dynamic navigation
- **Print Friendly**: Optimized styles for printing
- **SEO Ready**: Semantic HTML structure for better search engine visibility
- **Fast Loading**: Optimized CSS and JavaScript for quick page loads

## 🚀 Quick Start

### Option 1: Direct Download
1. Download or clone this repository
2. Open `index.html` in your web browser
3. Start customizing with your information

### Option 2: Live Server (Recommended)
1. Open the project folder in VS Code
2. Install the "Live Server" extension
3. Right-click on `index.html` and select "Open with Live Server"

### Option 3: Simple HTTP Server
```bash
# If you have Python installed
python -m http.server 8000

# If you have Node.js installed
npx http-server

# Then open http://localhost:8000 in your browser
```

## 📁 File Structure

```
resume-web-template/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript functionality
├── package.json        # Project configuration
└── README.md           # This file
```

## 🎨 Customization Guide

### 1. Personal Information

Edit the following sections in `index.html`:

**Header Section (Lines 20-38):**
```html
<h1 class="name">Your Name</h1>
<h2 class="title">Your Job Title</h2>
<!-- Update contact information -->
<a href="mailto:your.email@example.com">your.email@example.com</a>
<a href="tel:+1234567890">+1 (234) 567-890</a>
```

**Profile Image:**
Replace the placeholder image URL on line 17:
```html
<img src="your-photo.jpg" alt="Profile Picture" id="profile-img">
```

### 2. Content Sections

**About Me (Lines 66-70):**
Replace the placeholder text with your personal summary.

**Experience (Lines 78-102):**
Update job titles, companies, dates, and responsibilities:
```html
<h3 class="job-title">Your Job Title</h3>
<span class="company">Your Company</span>
<span class="date-range">Start Date - End Date</span>
```

**Education (Lines 110-117):**
Add your educational background:
```html
<h3 class="degree">Your Degree</h3>
<span class="school">Your University</span>
<span class="graduation-date">Your Graduation Year</span>
```

**Skills (Lines 128-156):**
Customize skill categories and tags:
```html
<span class="skill-tag">Your Skill</span>
```

**Projects (Lines 166-204):**
Showcase your projects:
```html
<h3 class="project-title">Project Name</h3>
<p class="project-description">Project description...</p>
<a href="your-demo-link" class="project-link">Live Demo</a>
<a href="your-github-link" class="project-link">GitHub</a>
```

### 3. Color Customization

The template uses CSS custom properties for easy color customization. Update these values in `styles.css`:

```css
:root {
  --primary-color: #667eea;      /* Main theme color */
  --secondary-color: #764ba2;    /* Gradient end color */
  --text-color: #333;           /* Main text color */
  --background-color: #f8fafc;  /* Page background */
  --card-background: white;     /* Card backgrounds */
}
```

### 4. Fonts

The template uses the Inter font from Google Fonts. To change fonts:

1. Replace the Google Fonts link in the `<head>` section:
```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@300;400;600;700&display=swap" rel="stylesheet">
```

2. Update the font-family in CSS:
```css
body {
    font-family: 'YourFont', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}
```

### 5. Adding New Sections

To add a new section:

1. Add navigation link:
```html
<li><a href="#newsection" class="nav-link">New Section</a></li>
```

2. Add section content:
```html
<section id="newsection" class="section">
    <h2 class="section-title">New Section Title</h2>
    <div class="section-content">
        <!-- Your content here -->
    </div>
</section>
```

## ⚙️ JavaScript Features

### Built-in Functionality
- Smooth scrolling navigation
- Active section highlighting
- Scroll-to-top button
- Dark mode toggle with persistence
- Typing effect for job title
- Hover animations for interactive elements
- Print optimization

### Customizing the Typing Effect

Edit the `typingTexts` array in `script.js` (line 350):
```javascript
const typingTexts = [
    'Your Job Title',
    'Your Specialty 1',
    'Your Specialty 2',
    'Your Specialty 3'
];
```

### Disabling Features

To disable specific JavaScript features, comment out the initialization calls in the `DOMContentLoaded` event listener:

```javascript
document.addEventListener('DOMContentLoaded', function() {
    initSmoothScrolling();
    initActiveNavigation();
    // initTypingEffect();        // Comment out to disable
    // initThemeToggle();         // Comment out to disable
});
```

## 🎯 SEO Optimization

### Meta Tags
Add these meta tags to the `<head>` section for better SEO:

```html
<meta name="description" content="Your professional resume - Your Name, Job Title">
<meta name="keywords" content="your, keywords, here">
<meta name="author" content="Your Name">

<!-- Open Graph for social media -->
<meta property="og:title" content="Your Name - Resume">
<meta property="og:description" content="Professional resume of Your Name">
<meta property="og:image" content="your-photo.jpg">
<meta property="og:url" content="https://yourwebsite.com">
```

### Schema Markup
Consider adding structured data for better search engine understanding:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Your Name",
  "jobTitle": "Your Job Title",
  "email": "your.email@example.com",
  "url": "https://yourwebsite.com"
}
</script>
```

## 📱 Mobile Optimization

The template is fully responsive with breakpoints at:
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: 320px - 767px

Mobile-specific optimizations include:
- Collapsible navigation
- Touch-friendly button sizes
- Optimized font sizes
- Adjusted spacing and padding

## 🖨️ Print Styles

The template includes print-specific CSS for professional PDF generation:
- Removes interactive elements
- Optimizes colors for printing
- Adjusts layout for paper format
- Ensures content fits properly

To generate a PDF:
1. Use the print button on the page
2. Or press Ctrl+P (Cmd+P on Mac)
3. Select "Save as PDF" in print dialog

## 🌐 Deployment

### GitHub Pages
1. Push your customized template to a GitHub repository
2. Go to repository Settings → Pages
3. Select source branch (usually `main`)
4. Your site will be available at `https://username.github.io/repository-name`

### Netlify
1. Drag and drop your project folder to [Netlify Drop](https://app.netlify.com/drop)
2. Or connect your GitHub repository for automatic deployments

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in your project directory
3. Follow the prompts to deploy

## 🛠️ Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Internet Explorer 11+ (limited support)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📧 Support

If you have any questions or need help customizing your resume, feel free to:
- Open an issue on GitHub
- Contact: your.email@example.com

## 🚀 What's Next?

Consider these enhancements for your resume:
- Add a blog section
- Include testimonials
- Add a contact form with backend
- Implement analytics tracking
- Add more animations and micro-interactions
- Create multiple theme options

---

**Happy job hunting! 🎯**