# Shikha Gupta - Portfolio Website

A modern, responsive portfolio website built with HTML5 and CSS3. This project demonstrates clean code practices, responsive design, and modern web development techniques.

Portfolio of Shikha Gupta - Full-Stack Developer and Computer Science Engineering student passionate about building scalable web applications.

## Project Structure

```
portfolio-site/
├── index.html          # Home page with hero section, projects, and skills
├── about.html          # About page with personal information
├── contact.html        # Contact page with contact form
├── styles/
│   └── main.css        # Global styles with responsive design
├── images/             # Directory for storing images
├── package.json        # Node.js package configuration
└── README.md           # Project documentation
```

## Features

✅ **3 Pages** - Home, About, and Contact pages with consistent navigation

✅ **Responsive Layout**
   - Mobile (≤768px): Stacked content with hamburger menu
   - Desktop (>768px): Multi-column sections with horizontal navigation

✅ **Modern CSS**
   - Flexbox/Grid for layout
   - Media queries for responsiveness
   - Hover effects on buttons and links
   - Smooth transitions and animations

✅ **User Experience**
   - Sticky navigation bar
   - Mobile-friendly hamburger menu
   - Interactive hover states
   - Clean and modern design

## Prerequisites

- Node.js (v14 or higher) - [Download here](https://nodejs.org/)
- npm (comes with Node.js)

Verify installation:
```bash
node --version
npm --version
```

## Getting Started

### Option 1: Using Node.js Development Server (Recommended)

1. Navigate to the `portfolio-site` directory:
   ```bash
   cd portfolio-site
   ```

2. Start the development server:
   ```bash
   npm start
   ```
   This will automatically open your browser at `http://localhost:8080`

3. For development with auto-reload (no cache):
   ```bash
   npm run dev
   ```

4. Alternative server (using serve package):
   ```bash
   npm run serve
   ```
   Opens at `http://localhost:3000`

### Option 2: Using VS Code Live Server

1. Open the `portfolio-site` folder in VS Code
2. Install the "Live Server" extension if not already installed
3. Right-click on `index.html` and select "Open with Live Server"
4. The website will open in your default browser

### Option 3: Direct Browser Opening

1. Navigate to the `portfolio-site` folder
2. Double-click on `index.html` to open it in your browser
3. Note: Some features may be limited when opened directly

## Customization

### Images

The portfolio currently uses the following images located in the `images/` directory:
- `project1.jpg.png` - Project One image (Home page)
- `project2.jpg.jpeg` - Project Two image (Home page)
- `project3.jpg.jpeg` - Project Three image (Home page)
- `profile.jpg.jpg` - Profile picture (About page)

**To replace images:**
1. Place your new images in the `images/` directory
2. Update the `src` attributes in the HTML files:
   - Project images: Edit `index.html` (lines 40, 48, 56)
   - Profile image: Edit `about.html` (line 31)
3. See `images/README.md` for more details

### Changing Colors

Edit the CSS variables in `styles/main.css`:
```css
:root {
    --primary-color: #4a90e2;
    --secondary-color: #2c3e50;
    --accent-color: #e74c3c;
    /* ... other variables */
}
```

### Updating Content

- **Home page**: Edit `index.html` to update project cards and skills
- **About page**: Edit `about.html` to update personal information
- **Contact page**: Edit `contact.html` to update contact details

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Media Queries)
- Vanilla JavaScript (for hamburger menu and form handling)
- Node.js & npm (for development server)

## Current Status

✅ Portfolio name personalized (Shikha Gupta)  
✅ Images added and configured  
✅ Content personalized with bio and skills  
✅ Contact information updated  
✅ All pages linked and functional  

## Next Steps

- [ ] Implement contact form backend
- [ ] Add more interactive animations
- [ ] Optimize images for web (compress file sizes)
- [ ] Add detailed project descriptions and links
- [ ] Deploy to GitHub Pages or Netlify

## License

This project is open source and available for educational purposes.
