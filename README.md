# ClothingCo - Static Product Landing Page

A modern, SEO-friendly product landing page for a clothing brand built with Astro, Vanilla JavaScript, and Tailwind CSS.

## 🚀 Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **SEO Optimized**: Meta tags, semantic HTML, and proper structure for search engines
- **Static Site**: Fast loading with no backend dependencies
- **Modern UI**: Beautiful design with Tailwind CSS utility classes
- **Interactive Elements**: Vanilla JavaScript for cart functionality and mobile menu
- **Product Categories**: Organized display of Men's, Women's, and Kids' clothing
- **Customer Testimonials**: Horizontally scrollable testimonial cards
- **Contact Information**: Complete footer with contact details and social links

## 📁 Project Structure

```
test-astro/
├── src/
│   ├── components/
│   │   ├── Header.astro          # Navigation header with mobile menu
│   │   ├── Hero.astro            # Hero section with call-to-action
│   │   ├── ProductCard.astro     # Individual product display card
│   │   ├── ProductSection.astro  # Product category sections
│   │   ├── Testimonials.astro    # Customer testimonials carousel
│   │   └── Footer.astro          # Footer with contact info
│   ├── data/
│   │   ├── products.json         # Product data for all categories
│   │   └── testimonials.json     # Customer testimonial data
│   ├── layouts/
│   │   └── Layout.astro          # Main layout with SEO meta tags
│   ├── pages/
│   │   └── index.astro           # Main landing page
│   └── styles/
│       └── global.css            # Tailwind CSS imports
├── public/                        # Static assets (images, favicon)
├── astro.config.mjs              # Astro configuration
├── package.json                   # Dependencies and scripts
└── README.md                     # This file
```

## 🛠️ Tech Stack

- **Astro**: Static site generator for fast, SEO-friendly websites
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Vanilla JavaScript**: No frontend frameworks, pure JS for interactivity
- **JSON**: Data storage for products and testimonials

## 🚀 Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. **Clone or navigate to the project directory**
   ```bash
   cd test-astro
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:4321` to view the site

### Build for Production

```bash
npm run build
```

The built files will be in the `dist/` directory.

## 📊 Data Structure

### Products JSON (`src/data/products.json`)
```json
{
  "men": [
    {
      "id": "m1",
      "title": "Classic White T-Shirt",
      "description": "Premium cotton crew neck t-shirt perfect for everyday wear",
      "price": 29.99,
      "image": "/images/men-tshirt.jpg",
      "category": "men"
    }
  ]
}
```

### Testimonials JSON (`src/data/testimonials.json`)
```json
[
  {
    "id": "t1",
    "name": "Sarah Johnson",
    "initials": "SJ",
    "feedback": "Amazing quality! The women's collection fits perfectly...",
    "rating": 5
  }
]
```

## 🎨 Customization

### Adding Products
1. Edit `src/data/products.json`
2. Add new products to the appropriate category array
3. Include all required fields: `id`, `title`, `description`, `price`, `image`, `category`

### Adding Testimonials
1. Edit `src/data/testimonials.json`
2. Add new testimonial objects with required fields
3. Include: `id`, `name`, `initials`, `feedback`, `rating`

### Styling
- All styling is done with Tailwind CSS utility classes
- Custom styles can be added in component `<style>` blocks
- Global styles can be modified in `src/styles/global.css`

## 🔧 Key Features Explained

### SEO Optimization
- Semantic HTML structure
- Meta tags for social sharing
- Proper heading hierarchy
- Alt text for images (when added)
- Fast loading static site

### Responsive Design
- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px)
- Flexible grid layouts
- Touch-friendly navigation

### Interactive Elements
- Mobile menu toggle
- Add to cart functionality
- Horizontal testimonial scrolling
- Smooth anchor link navigation

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Astro documentation](https://docs.astro.build/)
2. Review the [Tailwind CSS documentation](https://tailwindcss.com/docs)
3. Open an issue in the repository

---

**Built with ❤️ using Astro, Tailwind CSS, and Vanilla JavaScript**
