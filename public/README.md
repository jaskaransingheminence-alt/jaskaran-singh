# CJ Infotech - AI-First Product Innovation Website

A modern, responsive website for CJ Infotech, showcasing AI-first solutions and cutting-edge technology services.

## 🌟 Features

- **Modern Design**: Clean, professional design with smooth animations and transitions
- **AI-First Focus**: Specialized content highlighting AI, ML, and automation services
- **Fully Responsive**: Optimized for mobile, tablet, and desktop devices
- **Performance Optimized**: Fast loading with lazy loading and optimized assets
- **Accessibility**: WCAG compliant with keyboard navigation and screen reader support
- **Interactive Elements**: Smooth scrolling, form validation, and dynamic animations

## 🏗️ Structure

```
public/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # Custom CSS with animations and responsive design
├── js/
│   └── script.js      # Interactive JavaScript functionality
├── images/            # Image assets (placeholder directory)
└── README.md          # This file
```

## 🎨 Design Features

### Color Scheme
- **Primary**: #1e40af (Blue-700)
- **Secondary**: #0891b2 (Cyan-600) 
- **Accent**: #06b6d4 (Cyan-500)
- **Background**: White and Gray tones

### Typography
- **Font**: Inter (Google Fonts)
- **Hierarchy**: Clear heading structure for accessibility
- **Responsive**: Scales appropriately across devices

## 📱 Sections

1. **Header & Navigation**
   - Sticky header with smooth scroll effect
   - Mobile-responsive hamburger menu
   - Logo and navigation links

2. **Hero Section**
   - Full-screen hero with gradient background
   - Animated text with fade-in effects
   - Call-to-action button

3. **Services Section**
   - 6 service cards with hover effects:
     - Generative AI
     - Agentic Systems
     - Web & Mobile Development
     - RPA & Automation
     - Cloud Infrastructure
     - MLOps

4. **Industries Section**
   - 6 industry-specific cards:
     - Healthcare
     - EdTech
     - Travel & Hospitality
     - Retail
     - Real Estate
     - Supply Chain

5. **Process Section**
   - 5-step timeline visualization:
     - Discovery & Strategy
     - Architecture & Design
     - Model Development
     - Deployment
     - Monitoring & Evolution

6. **Testimonials Section**
   - 3 client testimonials with photos
   - Responsive grid layout
   - Company logos and quotes

7. **Contact Section**
   - Contact form with validation
   - 4 global office locations:
     - Ludhiana, India
     - Mohali, India
     - Brampton, Canada
     - Brooklyn, NY, USA

8. **Footer**
   - Company branding
   - Copyright information

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Web server (for local development)

### Local Development

1. **Clone or download** the project files
2. **Navigate** to the public directory
3. **Start a local server**:

   Using Python 3:
   ```bash
   python -m http.server 8000
   ```

   Using Node.js (http-server):
   ```bash
   npx http-server . -p 8000
   ```

   Using PHP:
   ```bash
   php -S localhost:8000
   ```

4. **Open** your browser and go to `http://localhost:8000`

### Production Deployment

This website is production-ready and can be deployed to any static hosting service:

- **Netlify**: Drag and drop the `public` folder
- **Vercel**: Connect your repository or upload files
- **GitHub Pages**: Push to a repository and enable Pages
- **AWS S3**: Upload files to an S3 bucket with static hosting
- **Traditional Web Hosting**: Upload files to your web server's public directory

## 🎯 Customization

### Content Updates
- Edit `index.html` to update text, links, and structure
- Modify contact information in the contact section
- Update testimonials with real client data

### Styling Changes
- Customize colors in the Tailwind config section of `index.html`
- Modify `css/style.css` for additional styling
- Update animations and transitions as needed

### Functionality Updates
- Modify `js/script.js` to add new interactive features
- Integrate with real form submission services
- Add analytics tracking code

## 🔧 Technical Details

### Dependencies
- **Tailwind CSS**: v3.x (CDN)
- **Google Fonts**: Inter font family
- **Vanilla JavaScript**: No framework dependencies

### Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Performance Features
- Lazy loading for images
- Optimized animations with `prefers-reduced-motion`
- Efficient CSS with Tailwind utilities
- Minimal JavaScript for fast loading

## ♿ Accessibility

- Semantic HTML structure
- ARIA labels and roles
- Keyboard navigation support
- High contrast mode support
- Screen reader compatibility
- Focus management
- Alt text for images

## 📱 Responsive Design

### Breakpoints
- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

### Mobile Features
- Touch-friendly interface
- Collapsible navigation menu
- Optimized text sizes
- Proper spacing for touch targets

## 🔄 Form Integration

The contact form is ready for integration with:
- **Netlify Forms**: Add `data-netlify="true"` to the form
- **Formspree**: Update form action to Formspree endpoint
- **EmailJS**: Integrate with EmailJS service
- **Custom Backend**: Connect to your preferred form handling service

## 📊 Analytics Integration

Ready for analytics platforms:
- Google Analytics 4
- Google Tag Manager
- Facebook Pixel
- Custom tracking solutions

## 🛡️ Security

- No sensitive data exposed
- Form validation (client-side)
- Content Security Policy ready
- HTTPS recommended for production

## 📝 License

This project is created for CJ Infotech. All rights reserved.

## 🤝 Support

For support or customization requests:
- Email: contact@cjinfotech.com
- Website: [Your website URL]

---

**Built with ❤️ for the intelligent enterprise**