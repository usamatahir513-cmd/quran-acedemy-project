# 📖 Qur'an Academy - Online Learning Platform

A modern, professional website for an Islamic Qur'an learning academy built with HTML, CSS, and JavaScript. No human pictures - uses icons and geometric design elements instead.

## ✨ Features

- **Responsive Design** - Works seamlessly on mobile, tablet, and desktop devices
- **Modern UI** - Clean, professional interface with smooth animations
- **Mobile Menu** - Hamburger navigation for mobile devices
- **Multiple Sections**:
  - Hero section with call-to-action
  - Features highlighting academy benefits
  - 6 diverse courses (Tajweed, Memorization, Islamic Studies, Arabic, Writing, Family Package)
  - About section with statistics
  - Student testimonials with ratings
  - 3 pricing tiers (Basic, Premium, Elite)
  - Contact form with validation
  - Social media links

- **Interactive Features**:
  - Form validation and error handling
  - Success notifications
  - Smooth scroll navigation
  - Scroll animations
  - Counter animations for statistics
  - Enroll button interactions

- **Accessibility**:
  - Semantic HTML structure
  - Keyboard navigation support
  - Color contrast optimized
  - Mobile-friendly touch targets

## 📁 File Structure

```
quran-academy/
├── index.html       # Main HTML file with all sections
├── style.css        # CSS styling and responsive design
├── script.js        # JavaScript for interactivity
└── README.md        # This file
```

## 🚀 How to Use

### Option 1: Local File
1. Save all three files (`index.html`, `style.css`, `script.js`) in the same folder
2. Open `index.html` in your web browser
3. That's it! The website is ready to use

### Option 2: Web Server
1. Upload all files to your web hosting
2. Open the website URL in your browser

### Option 3: Development Server
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (if installed)
npx http-server
```

Then visit: `http://localhost:8000`

## 🎨 Customization Guide

### Change Colors
Edit the CSS variables in `style.css`:

```css
:root {
    --primary-color: #10b981;        /* Main green color */
    --secondary-color: #064e3b;      /* Dark green */
    --accent-color: #f59e0b;         /* Orange accent */
    --text-dark: #1f2937;            /* Dark text */
    --text-light: #6b7280;           /* Light gray text */
    --bg-light: #f9fafb;             /* Light background */
    --bg-white: #ffffff;             /* White background */
}
```

### Update Text Content
1. Open `index.html` in a text editor
2. Find the section you want to modify
3. Change text directly in the HTML
4. Common sections to modify:
   - Hero section: `<h2>` and `<p>` tags
   - Courses: Course names, descriptions, duration, level
   - Pricing: Plan names, prices, features
   - Contact: Email, phone, location information

### Add More Courses
Copy this template and add to the courses grid:

```html
<div class="course-card">
    <div class="course-icon">
        <i class="fas fa-[icon-name]"></i>
    </div>
    <h3>Course Name</h3>
    <p>Course description here</p>
    <div class="course-details">
        <span>Duration: X weeks</span>
        <span>Level: Beginner/Intermediate/Advanced</span>
    </div>
    <button class="btn btn-secondary">Enroll Now</button>
</div>
```

### Add More Testimonials
Copy this template and add to the testimonials grid:

```html
<div class="testimonial-card">
    <div class="rating">⭐⭐⭐⭐⭐</div>
    <p>"Your testimonial text here..."</p>
    <div class="testimonial-author">
        <div class="author-avatar">
            <i class="fas fa-[shape]"></i>
        </div>
        <div>
            <h4>Name</h4>
            <p>Course Type</p>
        </div>
    </div>
</div>
```

## 🎯 Sections Overview

### Hero Section
- Eye-catching banner with call-to-action button
- Animated geometric shapes
- Gradients and modern design

### Features Section
- 4 key benefits with icons
- Hover animations
- Responsive grid layout

### Courses Section
- 6 course cards with icons
- Course details (duration, level)
- Enroll buttons with notifications
- Featured course highlight

### About Section
- Academy description
- Statistics with counter animations
- Visual design element

### Testimonials
- Student reviews with star ratings
- Geometric avatar shapes
- Hover animations

### Pricing Section
- 3 subscription tiers
- Feature comparison
- Popular badge on recommended plan

### Contact Section
- Contact form with validation
- Contact information cards
- Email, phone, location details

### Footer
- Company info
- Quick links
- Social media links
- Copyright notice

## 🔧 Icons Used

The website uses Font Awesome icons (version 6.4.0). Common icons used:

- `fas fa-book-quran` - Qur'an book
- `fas fa-star` - Star
- `fas fa-crown` - Crown
- `fas fa-mosque` - Mosque
- `fas fa-language` - Language
- `fas fa-pen-fancy` - Pen/Writing
- `fas fa-users` - Users/Group
- `fas fa-laptop` - Computer
- `fas fa-certificate` - Certificate
- `fas fa-headphones` - Support

[View all available icons](https://fontawesome.com/icons)

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above (full experience)
- **Tablet**: 768px - 1199px (optimized layout)
- **Mobile**: Below 768px (single column, hamburger menu)
- **Small Mobile**: Below 480px (compact design)

## ✅ Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎓 Form Features

### Contact Form Validation
- All fields required
- Email format validation
- Success/error notifications
- Loading state on submit

### Enroll Buttons
- Click notifications
- Course name confirmation
- Simulated enrollment process

### Pricing Plans
- Interactive selection
- Plan confirmation

## 🌐 Deployment Options

### GitHub Pages (Free)
1. Create a GitHub repository
2. Upload files
3. Go to Settings → Pages
4. Select main branch as source
5. Website live at `https://username.github.io/repo-name`

### Netlify (Free)
1. Visit [netlify.com](https://netlify.com)
2. Drag and drop folder
3. Website deployed instantly

### Traditional Web Hosting
1. Upload files via FTP/SFTP
2. Website accessible via domain

## 🔐 Security Notes

- Contact form is client-side only (add backend for real submissions)
- No database included (add for real enrollment system)
- No payment processing (integrate Stripe/PayPal for real transactions)

## 📝 Future Enhancements

- [ ] Add backend API for enrollments
- [ ] Add database for student management
- [ ] Add payment gateway integration
- [ ] Add student dashboard/login system
- [ ] Add blog section
- [ ] Add FAQ section
- [ ] Add live chat support
- [ ] Add email notifications
- [ ] Add analytics tracking
- [ ] Add multi-language support

## 📄 License

This project is open source and available for educational and commercial use.

## 👨‍💻 Created With

- **HTML5** - Structure
- **CSS3** - Styling and animations
- **JavaScript (Vanilla)** - Interactivity
- **Font Awesome 6.4.0** - Icons

## 📞 Support

For modifications or questions:
1. Edit the HTML/CSS/JS files directly
2. Test in your browser
3. Deploy when ready

## 🎯 Quick Customization Checklist

- [ ] Change academy name (navbar, footer, hero)
- [ ] Update contact information (contact section, footer)
- [ ] Modify course offerings
- [ ] Update pricing
- [ ] Change brand colors
- [ ] Add social media links
- [ ] Update testimonials
- [ ] Customize statistics
- [ ] Add your logo
- [ ] Deploy to hosting

---

**Made with ❤️ for Islamic Education** 📖
