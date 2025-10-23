# Cafe Latrio-Berlin Website

A professional, responsive website for Cafe Latrio-Berlin, a charming family-owned coffee shop in Berlin's Mitte district serving homemade Turkish cuisine, fresh bagels, and delicious cakes.

## Design Inspiration

The website design was carefully crafted based on the actual cafe's aesthetic:

- **Color Scheme**: Warm terracotta red (#B8432A) from the cafe's signage, complemented by cream, beige, and olive green tones that reflect the cozy interior with hanging plants
- **Typography**: Elegant serif headings (Playfair Display) paired with clean sans-serif body text (Lato) for readability
- **Atmosphere**: The design captures the warm, welcoming ambiance visible in the cafe's interior photos - featuring natural elements, comfortable seating, and Berlin-themed artwork

## Features

- **Fully Responsive**: Mobile-first design that works seamlessly on all devices (320px to 4K)
- **Modern UI/UX**: Clean, professional aesthetic with smooth animations and transitions
- **SEO Optimized**: Semantic HTML5 markup with proper meta tags
- **Accessible**: WCAG 2.1 AA compliant with keyboard navigation support
- **Fast Loading**: Optimized images and efficient CSS/JS
- **Interactive Elements**:
  - Smooth scroll navigation
  - Mobile hamburger menu
  - Image gallery with modal view
  - Contact form with validation
  - Google Maps integration

## Sections

1. **Hero**: Eye-catching header with cafe storefront image
2. **About**: Story of the family-owned cafe with key features
3. **Menu**: Comprehensive menu with breakfast, lunch, coffee, and bakery items
4. **Gallery**: Photo showcase of food, drinks, and cafe atmosphere
5. **Hours**: Clear display of opening hours
6. **Contact**: Location details, phone, social media, map, and contact form
7. **Footer**: Quick links and additional information

## Technology Stack

- **HTML5**: Semantic markup
- **CSS3**: Modern layout with Grid and Flexbox
- **JavaScript**: Vanilla JS (no dependencies)
- **Fonts**: Google Fonts (Playfair Display, Lato)
- **Maps**: Google Maps embed
- **Icons**: SVG icons for social media

## Local Setup

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Optional: Local web server (Python, Node.js, or VS Code Live Server)

### Installation

1. **Navigate to the project directory**:
   ```bash
   cd /Users/m./caffeberlin/cafe_latrio_berlin
   ```

2. **Open directly in browser**:
   - Double-click `index.html` to open in your default browser

   OR

3. **Run a local server** (recommended for full functionality):

   **Using Python 3**:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit: http://localhost:8000

   **Using Node.js (with http-server)**:
   ```bash
   npx http-server -p 8000
   ```
   Then visit: http://localhost:8000

   **Using VS Code Live Server**:
   - Install "Live Server" extension
   - Right-click `index.html` and select "Open with Live Server"

## Project Structure

```
cafe_latrio_berlin/
├── index.html              # Main HTML file
├── css/
│   └── styles.css         # All styles and responsive design
├── js/
│   └── script.js          # Interactive functionality
├── images/
│   ├── hero/              # Hero section images
│   │   └── by_owner_1.jpg
│   └── gallery/           # Gallery images
│       ├── vibe_1.jpg
│       ├── vibe_5.jpg
│       ├── food_drink_1.jpg
│       ├── cappuccino_1.jpg
│       ├── bagel_1.jpg
│       ├── cheesecake_2.jpg
│       ├── croissant_1.jpg
│       └── chocolate_cake_1.jpg
└── README.md              # This file
```

## Business Information

- **Name**: Cafe Latrio-Berlin (Café Latrio Bistro)
- **Address**: Monbijoupl. 4, 10178 Berlin, Germany
- **Phone**: +49 30 63969072
- **Website**: [latrio.de](https://latrio.de)
- **Instagram**: [@latriocafee](https://www.instagram.com/latriocafee/)
- **Facebook**: [LATRIO.de](https://www.facebook.com/www.LATRIO.de/)

### Hours
- **Monday - Friday**: 7:00 - 18:00
- **Saturday - Sunday**: 7:00 - 18:30

### Specialties
- Homemade Turkish cuisine (lunch plates)
- Fresh bagels with various toppings
- Artisanal cakes (chocolate cake, cheesecake, fruit tarts)
- Excellent coffee and cappuccino
- Breakfast platters (vegetarian options available)
- Fresh croissants and pastries

### Location Highlights
- Located in Berlin's Mitte district near Monbijoupark
- Family-owned and operated
- Everything made fresh in-house daily
- Cash only
- Cozy atmosphere with plants and Berlin-themed decor

## Browser Support

- Chrome/Edge (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- **Lighthouse Score Goals**:
  - Performance: 90+
  - Accessibility: 95+
  - Best Practices: 95+
  - SEO: 100

## Future Enhancements

- [ ] Online ordering/reservation system
- [ ] Multi-language support (German/English)
- [ ] Progressive Web App (PWA) features
- [ ] Blog section for cafe news and events
- [ ] Newsletter subscription
- [ ] Online menu with live updates
- [ ] Customer reviews integration

## Customization

To customize this website:

1. **Colors**: Edit CSS variables in `css/styles.css` under `:root`
2. **Content**: Update text in `index.html`
3. **Images**: Replace images in `images/` folder
4. **Menu**: Modify menu items in the menu section of `index.html`
5. **Contact Form**: Implement backend handling in `js/script.js`

## Deployment

### GitHub Pages
1. Push to GitHub repository
2. Go to Settings > Pages
3. Select branch and save
4. Site will be live at: `https://f246632.github.io/cafe_latrio_berlin/`

### Custom Domain
1. Add `CNAME` file with your domain
2. Configure DNS settings:
   - A record pointing to GitHub Pages IPs
   - CNAME record for www subdomain

### Other Hosting Options
- Netlify (drag & drop deployment)
- Vercel (automatic deployments)
- AWS S3 + CloudFront
- Traditional web hosting (upload via FTP)

## Support

For questions or issues:
- **GitHub**: Create an issue in the repository
- **Email**: Contact the cafe directly
- **Phone**: +49 30 63969072

## License

This website is created for Cafe Latrio-Berlin. All rights reserved.

## Credits

- **Design & Development**: Custom built based on actual cafe branding
- **Images**: Provided by cafe owner
- **Fonts**: Google Fonts (Playfair Display, Lato)
- **Maps**: Google Maps Platform

---

**Built with ☕ for Cafe Latrio-Berlin**
