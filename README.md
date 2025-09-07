# BimmerTech Vue.js Application

A modern Vue.js application for BMW coding and feature unlocking, featuring a dark theme design inspired by the BimmerTech website.

## Features

- **Dark Theme Design**: Modern, tech-oriented UI with teal/cyan accents
- **VIN Decoding**: Input VIN to unlock product compatibility
- **Product Grid**: Filterable and sortable product catalog
- **Shopping Cart**: Add/remove products with minimum order validation ($70)
- **Responsive Design**: Works on desktop and mobile devices
- **Category Filtering**: Filter products by BMW improvement areas
- **Search Functionality**: Search products by name, description, or category

## Product Categories

- **Infotainment**: iDrive customization and hidden features
- **Doors & Trunk**: Comfort access and automatic features
- **Navigation**: Advanced navigation and speed limit display
- **Service & Diagnostic**: Service intervals and diagnostic tools
- **Sound**: Audio enhancement and customization
- **Hardware**: Coding cables and adapters

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:3000`

## Usage

1. **Enter VIN**: Input your 17-character BMW VIN to unlock product compatibility
2. **Browse Products**: Use the category cards or product grid to explore available options
3. **Filter & Search**: Use the filter dropdowns and search bar to find specific products
4. **Add to Cart**: Click "Add to Cart" on products you want to purchase
5. **Review Cart**: Click the cart icon to review your selected items
6. **Checkout**: Proceed to checkout when your cart total reaches $70 or more

## Cart Logic

- Minimum order value: $70
- VIN must be provided before adding products to cart
- Cable products automatically include coding cable
- Ethernet adapters (Type A or Type C) can be added separately
- Cart persists during the session

## Technologies Used

- **Vue 3**: Progressive JavaScript framework
- **Vite**: Fast build tool and development server
- **CSS3**: Custom styling with CSS Grid and Flexbox
- **Font Awesome**: Icons for UI elements
- **Google Fonts**: Inter font family

## Project Structure

```
src/
├── App.vue          # Main application component
├── main.js          # Application entry point
└── style.css        # Global styles and theme
```

## Customization

The application uses CSS custom properties for easy theming:

```css
:root {
  --primary-bg: #0a0a0a;
  --secondary-bg: #1a1a1a;
  --accent-teal: #00d4aa;
  --accent-blue: #0099ff;
  --text-primary: #ffffff;
  --text-secondary: #a0a0a0;
}
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License - feel free to use this project for your own BMW coding applications.
