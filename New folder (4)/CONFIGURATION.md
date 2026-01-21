# Portfolio Configuration Guide

This guide will help you customize every aspect of your professional portfolio website.

## Table of Contents
1. [Basic Setup](#basic-setup)
2. [Personal Information](#personal-information)
3. [Colors & Branding](#colors--branding)
4. [Projects](#projects)
5. [Skills](#skills)
6. [Contact Information](#contact-information)
7. [Advanced Customization](#advanced-customization)

---

## Basic Setup

### Step 1: Replace Your Information

Open `index.html` and replace placeholder text with your information:

```html
<!-- Update the title -->
<title>Your Name | Portfolio</title>

<!-- Update logo/nav title -->
<div class="nav-logo">
    <i class="fas fa-code"></i> Your Name
</div>
```

### Step 2: Add Your Profile Image

Replace the placeholder image URL:

```html
<img src="https://via.placeholder.com/400x400" alt="Profile">
```

Replace with:
```html
<img src="path-to-your-image.jpg" alt="Your Name">
```

---

## Personal Information

### Hero Section (Landing Area)

Edit the welcome message:

```html
<h1 class="hero-title">
    <span class="word">Welcome</span>
    <span class="word">to My</span>
    <span class="word">Portfolio</span>
</h1>
<p class="hero-subtitle">Your Title | Your Focus | Your Strength</p>
```

### About Section

Update your bio:

```html
<p class="about-paragraph">
    I'm a passionate [YOUR PROFESSION] with [X] years of experience creating 
    [WHAT YOU CREATE]. I love [WHAT YOU LOVE].
</p>
```

### Footer

Update copyright:

```html
<p>&copy; 2024 Your Name. All rights reserved.</p>
```

---

## Colors & Branding

### Primary Colors

In `styles.css`, modify the CSS variables:

```css
:root {
    --primary-color: #6366f1;      /* Main color - Indigo */
    --secondary-color: #8b5cf6;    /* Secondary - Purple */
    --accent-color: #ec4899;       /* Accent - Pink */
    --dark-bg: #0f172a;            /* Dark background */
    --light-bg: #f8fafc;           /* Light background */
    --text-dark: #1e293b;          /* Dark text */
    --text-light: #94a3b8;         /* Light text */
    --border-color: #e2e8f0;       /* Border color */
}
```

### Color Palette Examples

#### Professional Blue
```css
--primary-color: #2563eb;
--secondary-color: #3b82f6;
--accent-color: #1e40af;
```

#### Vibrant Tech
```css
--primary-color: #00d4ff;
--secondary-color: #0099ff;
--accent-color: #ff0080;
```

#### Classic Dark
```css
--primary-color: #fff;
--secondary-color: #f3f4f6;
--accent-color: #1f2937;
```

### Update Logo Color

```html
<style>
    .nav-logo {
        color: #YOUR-PRIMARY-COLOR;
    }
</style>
```

---

## Projects

### Add a New Project

```html
<div class="project-card">
    <div class="project-image">
        <img src="project-screenshot.jpg" alt="Project Name">
        <div class="project-overlay">
            <a href="https://project-link.com" class="project-link">View Project</a>
        </div>
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Brief description of your project. Explain what problem it solves 
           and what technologies were used to build it.</p>
        <div class="project-tags">
            <span>Technology 1</span>
            <span>Technology 2</span>
            <span>Technology 3</span>
        </div>
    </div>
</div>
```

### Project Template Best Practices

1. **Image**: Use 400x250px images (or aspect ratio 16:10)
2. **Description**: 1-2 sentences explaining the project
3. **Tags**: 3-5 relevant technologies
4. **Link**: Make it open in new tab

```html
<a href="https://project-link.com" target="_blank" class="project-link">
    View Project
</a>
```

### Featured Projects Section

To highlight specific projects, duplicate the project-card and add a special class:

```html
<div class="project-card featured">
    <!-- Featured styling automatically applied -->
</div>
```

---

## Skills

### Add Skill Categories

```html
<div class="skill-category">
    <h3>Your Category</h3>
    <div class="skill-tags">
        <span class="skill-tag">Skill 1</span>
        <span class="skill-tag">Skill 2</span>
        <span class="skill-tag">Skill 3</span>
    </div>
</div>
```

### Organization Tips

- Keep 3-5 categories (Frontend, Backend, Tools, etc.)
- 5-8 skills per category
- Order by proficiency level
- Update regularly as you learn new skills

### Common Skill Categories

**Web Development:**
- Frontend: HTML5, CSS3, JavaScript, React, Vue.js
- Backend: Node.js, Python, Java, Express, Django
- Databases: MongoDB, PostgreSQL, MySQL, Firebase
- Tools: Git, Docker, AWS, CI/CD

**Design:**
- UI/UX: Figma, Adobe XD, Sketch, Wireframing
- Graphics: Adobe Creative Suite, Canva, GIMP
- Prototyping: Framer, Protopie, InVision

---

## Contact Information

### Update Contact Details

```html
<div class="info-item">
    <i class="fas fa-map-marker-alt"></i>
    <div>
        <h4>Location</h4>
        <p>Your City, Your Country</p>
    </div>
</div>

<div class="info-item">
    <i class="fas fa-envelope"></i>
    <div>
        <h4>Email</h4>
        <p>your.email@example.com</p>
    </div>
</div>

<div class="info-item">
    <i class="fas fa-phone"></i>
    <div>
        <h4>Phone</h4>
        <p>+1 (555) 123-4567</p>
    </div>
</div>
```

### Social Media Links

```html
<div class="social-links">
    <a href="https://github.com/yourprofile" class="social-link" target="_blank">
        <i class="fab fa-github"></i>
    </a>
    <a href="https://linkedin.com/in/yourprofile" class="social-link" target="_blank">
        <i class="fab fa-linkedin"></i>
    </a>
    <a href="https://twitter.com/yourhandle" class="social-link" target="_blank">
        <i class="fab fa-twitter"></i>
    </a>
    <a href="https://codepen.io/yourprofile" class="social-link" target="_blank">
        <i class="fab fa-codepen"></i>
    </a>
</div>
```

### Make Email Clickable

```html
<p><a href="mailto:your.email@example.com">your.email@example.com</a></p>
```

---

## Advanced Customization

### Custom Animations

Modify animation speed in `styles.css`:

```css
@keyframes float {
    0%, 100% {
        transform: translateY(0px);
    }
    50% {
        transform: translateY(-20px);  /* Adjust height */
    }
}
```

### Change Font

Add font import to top of `styles.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap');

body {
    font-family: 'Poppins', sans-serif;
}
```

### Add Sections

Create a new section in `index.html`:

```html
<section id="blog" class="blog">
    <div class="container">
        <h2 class="section-title">Blog Posts</h2>
        <!-- Your content here -->
    </div>
</section>
```

Add CSS styling:

```css
.blog {
    padding: 6rem 0;
    background: white;
}

.blog-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    margin-top: 3rem;
}
```

Add navigation link:

```html
<a href="#blog" class="nav-link">Blog</a>
```

### Dark Mode Support

Enable dark mode by adding to JavaScript:

```javascript
// In script.js
if (localStorage.getItem('darkMode') === 'true') {
    document.body.classList.add('dark-mode');
}
```

### SEO Optimization

```html
<head>
    <meta name="description" content="Professional portfolio of [Your Name]. 
        Full-stack developer specializing in [Your Specialization].">
    <meta name="keywords" content="developer, designer, [your skills]">
    <meta name="author" content="Your Name">
    <meta property="og:title" content="Your Name - Portfolio">
    <meta property="og:description" content="Professional portfolio...">
    <meta property="og:image" content="https://link-to-your-image.jpg">
</head>
```

### Analytics Integration

Add Google Analytics (add before closing `</head>` tag):

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Performance Optimization

1. **Optimize Images**: Compress images using TinyPNG or similar
2. **Lazy Loading**: Images already have lazy loading support
3. **Minify CSS/JS**: Use CSS Minifier and JS Minifier tools
4. **Caching**: Set up server-side caching

---

## Deployment

### Deploy to Vercel (Recommended)

1. Push to GitHub
2. Connect at vercel.com
3. Deploy with one click

### Deploy to GitHub Pages

1. Create `gh-pages` branch
2. Push files to that branch
3. Enable GitHub Pages in repository settings

### Deploy to Netlify

1. Drag and drop folder to Netlify
2. Or connect GitHub for automatic deployments

---

## Troubleshooting

### Images Not Showing?
- Check image file path
- Ensure images are in correct directory
- Use absolute URLs for external images

### Animations Not Working?
- Clear browser cache
- Check CSS syntax
- Ensure JavaScript is enabled
- Check browser compatibility

### Mobile Menu Not Opening?
- Clear cache
- Check if script.js is loaded
- Open developer tools (F12) and check for errors

---

## Tips & Best Practices

1. **Keep It Updated**: Update projects and skills regularly
2. **Use High-Quality Images**: First impression matters
3. **Clear Descriptions**: Explain your projects and skills clearly
4. **Mobile First**: Test on mobile devices
5. **Fast Loading**: Optimize images and assets
6. **Contact Info**: Make it easy to reach you
7. **Consistency**: Keep design consistent throughout
8. **Test Links**: Verify all links work correctly

---

## Resources

- **Icons**: fontawesome.com
- **Fonts**: fonts.google.com
- **Colors**: coolors.co
- **Images**: unsplash.com, pexels.com
- **Placeholders**: placeholder.com

---

Need more help? Check the main README.md file for additional information!
