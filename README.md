# DSTONE CREAMERIES 🍦

A modern, responsive ice cream shop website built with HTML, CSS, and JavaScript. Showcase your delicious ice cream flavors with an elegant design featuring smooth animations and a mobile-friendly experience.

![DSTONE CREAMERIES](assets/header.png)

## ✨ Features

- **Responsive Design** - Looks great on all devices (desktop, tablet, mobile)
- **Smooth Animations** - Engaging scroll reveal animations using ScrollReveal.js
- **Interactive Navigation** - Mobile-friendly hamburger menu
- **Product Showcase** - Display popular and best-selling ice cream flavors
- **Newsletter Subscription** - Email subscription form for discounts and updates
- **Social Media Integration** - Connect with customers via social platforms
- **Modern UI** - Clean, appetizing design with attractive color scheme

## 🛠️ Tech Stack

- **HTML5** - Semantic markup structure
- **CSS3** - Modern styling with Flexbox and Grid
- **JavaScript** - Interactive functionality and animations
- **Remix Icons** - Icon library for UI elements
- **ScrollReveal** - Scroll animation library

## 📁 Project Structure

```
dolahstone-creameries/
├── index.html          # Main HTML file
├── main.js            # JavaScript functionality
├── styles.css         # CSS styles
├── README.md          # Project documentation
└── assets/            # Images and media
    ├── banner.jpg
    ├── banner-1.png
    ├── banner-2.png
    ├── banner-3.png
    ├── discover-1.jpg
    ├── discover-2.jpg
    ├── discover-3.jpg
    ├── header.png
    ├── popular-1.png
    ├── popular-2.png
    └── popular-3.png
```

## 🚀 Getting Started

1. **Clone or Download the repository**
   
```
bash
   git clone <repository-url>
   cd dolahstone-creameries
   
```

2. **Open the project**
   - Simply open `index.html` in your web browser
   - Or use a local server:
     
```
bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js
     npx serve
     
```

3. **View the website**
   - Navigate to `http://localhost:8000` (or the port shown)

## 🎨 Customization

### Changing Colors
Edit the color variables in `styles.css`:
```
css
:root {
  --primary-color: #your-color;
  --secondary-color: #your-color;
}
```

### Adding New Ice Creams
In `index.html`, add new cards to the popular or discover sections:
```
html
<div class="popular__card">
  <img src="assets/your-image.png" alt="ice cream" />
  <div class="popular__card__content">
    <h4>Your Flavor Name</h4>
    <h3>#PRICE</h3>
  </div>
</div>
```

### Modifying Animations
Adjust the animation settings in `main.js`:
```
javascript
const scrollRevealOption = {
  distance: "50px",
  origin: "bottom",
  duration: 1000, // Adjust timing here
};
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📄 License

This project is for educational and demonstration purposes.

## 🙏 Acknowledgments

- [Remix Icons](https://remixicon.com/) for the icon library
- [ScrollReveal](https://scrollrevealjs.org/) for the animation library

---

Made with ❤️ by DSTONE CREAMERIES
