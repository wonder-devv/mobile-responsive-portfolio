# Cool Responsive Portfolio Website

A modern, fully responsive portfolio website showcasing professional web development, design, and digital marketing services. Built with clean HTML, CSS, and JavaScript with interactive features and smooth animations.

## Features

- **Responsive Design**: Fully mobile-responsive layout that adapts seamlessly to all screen sizes
- **Dark/Light Mode Toggle**: Built-in dark mode functionality for better user experience
- **Interactive Navigation**: Sticky header with smooth scrolling and active link highlighting
- **Smooth Animations**: Scroll reveal effects and smooth transitions throughout the site
- **Professional Sections**:
  - Home/Hero section with social media links
  - About Me section
  - Services showcase (Web Development, Graphic Design, Digital Marketing)
  - Portfolio/Projects gallery with 6 featured projects
  - Client testimonials with Swiper carousel
  - Contact form
  - Footer with top scroll button

- **Icon Library**: BoxIcons integration for modern icon designs
- **Carousel Functionality**: Swiper.js for smooth testimonial slider
- **Mobile Menu**: Responsive hamburger menu for mobile devices

## Project Structure

```
mobile-responsive-portfolio/
├── index.html          # Main HTML file with all sections
├── css/
│   └── style.css       # Complete stylesheet with responsive design
├── js/
│   └── script.js       # JavaScript for interactivity and animations
└── images/             # Image assets for portfolio and testimonials
    ├── home.png
    ├── about.png
    ├── portfolio1-6.jpg
    ├── testimonial1-3.jpg
```

## Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with CSS variables and flexbox
- **JavaScript**: Vanilla JS for DOM manipulation and interactivity
- **External Libraries**:
  - [Swiper.js](https://swiperjs.com/) - Carousel/slider functionality
  - [BoxIcons](https://boxicons.com/) - Icon library
  - [ScrollReveal.js](https://scrollrevealjs.org/) - Scroll animation effects
  - [Google Fonts (Poppins)](https://fonts.google.com/) - Typography

## Key Functionality

### Navigation
- Fixed sticky header that appears after scrolling 100px
- Active link highlighting based on scroll position
- Responsive mobile menu with hamburger icon
- Smooth scroll behavior

### Dark Mode
- Toggle between light and dark themes
- Uses CSS variables for easy theme switching
- Persists through user preference

### Animations
- ScrollReveal effects for elements appearing on scroll
- Rotating profession box animation
- Smooth transitions and hover effects
- Swiper carousel for testimonials with pagination and navigation buttons

### Contact Form
- Input fields for name, email, mobile number, subject, and message
- Submit button for form submission
- Responsive layout

## Color Scheme

- **Primary Color**: `#754ef9` (Purple)
- **Background (Light)**: `#fdfdfd` (Almost white)
- **Background (Dark)**: `#0b061f` (Very dark purple)
- **Text (Light)**: `#333` (Dark gray)
- **Text (Dark)**: `#fdfdfd` (Almost white)

## Getting Started

1. Clone or download the project files
2. Open `index.html` in a web browser
3. No build process or dependencies installation required
4. All external libraries are loaded from CDNs

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Customization

### Update Profile Information
- Edit the name, bio, and description in the home and about sections
- Replace placeholder images in the `images/` folder
- Update social media links in the social media section

### Modify Colors
- Update CSS variables in `style.css` under `:root` selector
- `--main-color`: Primary accent color
- `--bg-color`: Background color
- `--text-color`: Text color

### Add Services
- Add new `.services-box` divs in the services section
- Update with appropriate icons and descriptions

### Update Portfolio
- Add new `.portfolio-box` divs with project images
- Update project titles and descriptions in the portfolio layer

## Performance Optimizations

- CSS variables for efficient theme switching
- Optimized animations using transform and opacity
- External CDN resources for faster loading
- Lazy loading compatible structure

## Future Enhancements

- Contact form backend integration
- Blog section with dynamic content
- Project filtering by category
- Newsletter subscription functionality
- SEO optimization

## License

This project is open source and available for personal and commercial use.

## Author

Created as a responsive portfolio template by Coding Stella.

---

**Note**: Replace placeholder images and content with your own information to personalize this portfolio.
