# 🍅 Tomato - Food Delivery App (Frontend)

A modern, responsive food ordering web application built with React and Vite. Browse through various food categories, add items to your cart, and place orders with an intuitive user interface.

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation & Running

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run ESLint
npm run lint
```

The app will be available at `http://localhost:5173`

## ✨ Features

- **🏠 Home Page**: Hero section with featured content and call-to-action
- **📋 Menu Categories**: Browse food items by categories (Salad, Rolls, Deserts, Sandwich, Cake, Pure Veg, Pasta, Noodles)
- **🔍 Category Filter**: Dynamic filtering of food items based on selected category
- **🛒 Shopping Cart**: 
  - Add/remove items with quantity controls
  - Real-time cart total calculation
  - Delivery fee calculation ($2 for orders, free for empty cart)
  - Visual indicator on cart icon
- **📱 Responsive Design**: Mobile-friendly interface
- **🔐 Login/Signup Modal**: Authentication UI (frontend only)
- **📦 Order Placement**: Checkout page with delivery information form
- **💳 Promo Code**: Input field for promotional codes (UI placeholder)
- **📲 App Download Section**: Links to Play Store and App Store

## 🛠️ Tech Stack

- **React 19** - UI library
- **Vite 7** - Build tool and dev server
- **React Router 7** - Client-side routing
- **Context API** - State management
- **CSS3** - Styling

## 📁 Project Structure

```
src/
├── App.jsx                    # Main app component with routing
├── main.jsx                   # App entry point
├── index.css                  # Global styles
├── assets/
│   └── assets.js             # Static assets and food data
├── component/
│   ├── Navbar/               # Navigation bar with cart indicator
│   ├── Header/               # Hero section
│   ├── ExploreMenu/          # Category filter menu
│   ├── FoodDisplay/          # Food items grid
│   ├── FoodItem/             # Individual food item card
│   ├── Footer/               # Footer with social links
│   ├── LoginPopup/           # Login/signup modal
│   └── AppDownload/          # App download section
├── context/
│   └── StoreContext.jsx      # Global state management
└── pages/
    ├── Home/                 # Home page
    ├── Cart/                 # Shopping cart page
    └── PlaceOrder/           # Checkout page
```

## 🔑 Key Components

### Context (State Management)
[StoreContext.jsx](src/context/StoreContext.jsx) manages:
- `food_list` - Array of 32 food items across 8 categories
- `cartItems` - Shopping cart state
- `addToCart()` - Add item or increment quantity
- `removeFromCart()` - Decrement quantity
- `getTotalCartAmount()` - Calculate total price

### Routing
[App.jsx](src/App.jsx) defines three routes:
- `/` - Home page
- `/cart` - Shopping cart
- `/order` - Place order/checkout

### Data
[assets.js](src/assets/assets.js) contains:
- Static image imports
- Menu categories list (8 categories)
- Food items list (32 items with id, name, price, description, category, image)

## 📝 Notes

- **No Backend Integration**: All data is static and stored in memory. Cart resets on page refresh.
- **Authentication**: Login/signup modal is UI-only with no actual authentication.
- **Payment**: No payment gateway integration - checkout is for demonstration only.
- **Promo Codes**: Input field exists but no validation or application logic.

## 🎨 Customization

- Food items and menu data: Edit [src/assets/assets.js](src/assets/assets.js)
- Styling: Each component has its own CSS file
- Routes: Modify [src/App.jsx](src/App.jsx)
- State logic: Update [src/context/StoreContext.jsx](src/context/StoreContext.jsx)

## 📄 License

This is a demonstration project for educational purposes.
