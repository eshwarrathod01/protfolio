# Harshitha V - Mobile Developer Portfolio

A modern, responsive portfolio website showcasing expertise in React Native, iOS, and Android development with AI/ML integration.

## 📋 Features

- **Responsive Design**: Mobile-first approach with full responsiveness across all devices
- **Modern UI**: Clean, professional design with gradient accents and smooth animations
- **Interactive Elements**: 
  - Smooth scroll navigation
  - Hover effects and transitions
  - Intersection Observer animations
  - Contact form with validation
- **Sections Included**:
  - Hero/Landing section
  - About Me with key statistics
  - Technical Skills (categorized by expertise)
  - Professional Experience (timeline view)
  - React Native + AI Projects
  - Education
  - Contact Information & Form
  - Footer with social links

## 🚀 Quick Start

### Option 1: Open Locally
1. Navigate to the portfolio folder
2. Open `index.html` in your web browser
3. That's it! The portfolio is fully functional offline

### Option 2: Deploy Online

#### GitHub Pages (Free)
1. Create a GitHub repository
2. Push these files to the repository
3. Go to Settings → Pages → Source: Deploy from branch
4. Select `main` branch and `/root` folder
5. Your portfolio will be live at `https://yourusername.github.io/portfolio-repo`

#### Netlify (Free)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop your portfolio folder
3. Your site is live instantly with a Netlify URL
4. Can connect custom domain

#### Vercel (Free)
1. Go to [vercel.com](https://vercel.com)
2. Import your GitHub repository
3. Deploy with one click
4. Get automatic previews for each push

## 📁 File Structure

```
d:\Harshitha\
├── index.html          # Main HTML file with all sections
├── styles.css          # Complete styling and responsive design
├── script.js           # Interactive features and animations
└── README.md           # This file
```

## 🎨 Customization

### Change Colors
Edit the CSS variables in `styles.css` (lines 1-12):
```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #ec4899;    /* Accent color */
    --dark-bg: #0f172a;            /* Dark background */
    /* ... more colors ... */
}
```

### Update Content
- **Hero Section**: Edit text in `<section id="home">`
- **About Section**: Modify content in `<section id="about">`
- **Skills**: Add/remove skill tags in `<section id="skills">`
- **Experience**: Update job details in `<section id="experience">`
- **Projects**: Add new project cards in `<section id="projects">`
- **Contact**: Update contact information in `<section id="contact">`

### Add New Sections
Simply create a new `<section>` with an ID, add styling in CSS, and link it in the navigation.

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🔧 Features Explained

### Navigation
- Fixed navbar with smooth scroll links
- Active section highlighting
- Responsive menu

### Animations
- Fade-in effects on scroll (Intersection Observer)
- Hover transformations on cards
- Smooth transitions throughout

### Contact Form
- Form validation (name, email required)
- Email format validation
- Success message notification
- Keyboard shortcuts:
  - Press 'H': Scroll to home
  - Press 'C': Scroll to contact

### Performance
- Optimized CSS with minimal bundle size
- No external dependencies (except Font Awesome icons)
- Fast load times
- Lighthouse-friendly

## 🌐 Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📧 Contact Information

- **Phone**: (346) 452-7277
- **Email**: hvislavath21@gmail.com
- **Location**: Plano, TX
- **LinkedIn**: linkedin.com/in/harshithavislavath

## 🔗 Social Links

Update social media links in the footer section to connect:
- LinkedIn
- GitHub
- Twitter/X
- Email

## 💡 Tips

1. **Add a Profile Photo**: Add an image element in the about section
2. **Connect Your GitHub**: Link to your repositories in the projects section
3. **Add Blog Posts**: Create a blog section to showcase thought leadership
4. **Add Testimonials**: Include client/colleague testimonials
5. **Dark Mode**: The CSS structure allows easy dark mode implementation
6. **Analytics**: Add Google Analytics for tracking visitors

## 📄 License

Feel free to use this portfolio template for personal use.

## 🎯 Next Steps

1. Deploy to GitHub Pages, Netlify, or Vercel (see deployment section)
2. Add a custom domain
3. Share your portfolio on LinkedIn and GitHub
4. Keep updating with new projects and experiences
5. Monitor analytics and iterate on design

---

Last Updated: April 2025
