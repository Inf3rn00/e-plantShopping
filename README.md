# Paradise Nursery — `e-plantShopping`

A front-end e-commerce web application for browsing and purchasing houseplants, built with React, Vite, and Redux Toolkit as the final project for the Coursera / IBM Front-End Development course.

---

## Features

- **Landing Page:** Welcomes visitors with the Paradise Nursery brand overview, background image, and a **Get Started** button linking directly to the product catalog.
- **Categorized Product Catalog:** Displays houseplants organized into categories (e.g., Air Purifying Plants, Aromatic Fragrant Plants, Insect Repellent Plants, Medicinal Plants, Low Maintenance Plants), each with an image, name, description, and price.
- **Dynamic Add to Cart:** Clicking **Add to Cart** updates the cart state in Redux, increments the cart badge count in the navigation bar, and disables the button (changing it to **Added to Cart**) to prevent duplicate entries.
- **Interactive Shopping Cart:**
  - Displays all selected items with thumbnail, unit price, and subtotal per plant.
  - Increment (`+`) and decrement (`-`) item quantities in real time; removing an item re-enables its **Add to Cart** button on the catalog page.
  - Delete individual items from the cart.
  - Live calculation of total cart quantity and total cost.
  - **Continue Shopping** navigation back to the catalog and a **Checkout** placeholder alert.

## Tech Stack

- **UI Library:** React
- **State Management:** Redux Toolkit (`@reduxjs/toolkit`, `react-redux`)
- **Build Tool:** Vite
- **Styling:** CSS3
- **Deployment:** GitHub Pages (`gh-pages`)

## Project Structure

```text
e-plantShopping/
├── public/
├── src/
│   ├── AboutUs.jsx        # Company overview component
│   ├── AboutUs.css
│   ├── App.jsx            # Main layout & landing-to-catalog transition
│   ├── App.css
│   ├── CartItem.jsx       # Shopping cart view & quantity/total logic
│   ├── CartItem.css
│   ├── CartSlice.jsx      # Redux slice (addItem, removeItem, updateQuantity)
│   ├── ProductList.jsx    # Navigation bar & categorized plant catalog
│   ├── ProductList.css
│   ├── store.js           # Redux store configuration
│   └── main.jsx           # Application entry point
├── index.html
├── package.json
└── vite.config.js
