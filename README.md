# 🛍️ Nxt Trendz App  

An eCommerce web application built with **React.js**, implementing authentication, protected routes, product listing with filters, product details, and cart management features.  

This project is inspired by modern eCommerce platforms and was developed as part of learning **full-stack development with React**.  

---

## 🚀 Features  

### 🔑 Authentication  
- Login with API integration (`https://apis.ccbp.in/login`).  
- Displays error message for invalid credentials.  
- Stores **jwt_token** in cookies for authentication.  
- Redirect rules:  
  - Unauthenticated users → `/login`.  
  - Authenticated users → `/`.  
- Logout clears token and redirects to `/login`.  

### 🔒 Protected Routes  
- Home (`/`), Products (`/products`), Cart (`/cart`), and Product Details (`/products/:id`) are **protected**.  
- Only accessible with a valid authentication token.  

### 🛍️ Products  
- Fetch products from API (`https://apis.ccbp.in/products`).  
- Features:  
  - 🔍 Search by title.  
  - 🗂️ Filter by category.  
  - ⭐ Filter by rating.  
  - 💲 Sort by price.  
  - ❌ Clear filters.  
- Handles:  
  - ⏳ Loading state (with loader).  
  - 📭 Empty state (No products found).  
  - ⚠️ Failure state (Error view).  

### 📦 Product Details  
- Dynamic route: `/products/:id`.  
- Fetch product details from API.  
- Displays: image, description, price, brand, availability, rating, and reviews.  
- ➕/➖ Quantity selector (minimum 1).  
- Shows **similar products** list.  
- Handles API failure with retry navigation.  

### 🛒 Cart  
- Add to Cart feature using **React Context API**.  
- Features:  
  - Add product (update if already exists).  
  - ➕ Increment / ➖ Decrement quantity.  
  - ❌ Remove single product.  
  - 🗑️ Remove all products.  
  - 🧾 Cart summary: total items + total cost.  
  - 📭 Empty cart view.  

---

## 🛠️ Tech Stack  
- **Frontend**: React.js, React Router, Context API  
- **State Management**: Context API  
- **Authentication**: JWT with cookies (js-cookie)  
- **Icons**: react-icons (`BsPlusSquare`, `BsDashSquare`, `AiFillCloseCircle`)  
- **Styling**: CSS3 (responsive design, flex/grid, box shadows)

---

## ⚙️ Setup & Installation  

Clone the repository:  
```bash
git clone https://github.com/Shivaprasad-webdev/nxt-trendz
cd nxt-trendz
```

Install dependencies:  
```bash
npm install
```

Start the development server:  
```bash
npm start
```

The app runs on 👉 [http://localhost:3000/](http://localhost:3000/).  

---

## 🔑 User Credentials  

**Prime User**  
- Username: `rahul`  
- Password: `rahul@2021`  

**Non-Prime User**  
- Username: `raja`  
- Password: `raja@2021`  

---

### 💻 Laptop View  
 [Laptop Products](./public/screenshots/laptop/login1.png)  
 [Laptop Home](./public/screenshots/laptop/home1.png)
 [Laptop Products](./public/screenshots/laptop/products1.png) 
 [Laptop Products](./public/screenshots/laptop/cart1.png)  

### 📱 Mobile View  
 [Mobile Login](./public/screenshots/mobile/login.png)
 [Mobile Cart](./public/screenshots/mobile/home.png)
 [Mobile Cart](./public/screenshots/mobile/products.png)
 [Mobile Cart](./public/screenshots/mobile/cart.png)  

---

🔗 [View App]()
## 🌐 Live Demo  
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Now-blue?style=for-the-badge)](https://shivanxtrendz07.ccbp.tech)  

## 🎥 Demo Video  
[▶ Watch Demo](https://drive.google.com/file/d/1HUq3Pdx0ceH15An9K3tMaB5KJPeXQi7U/view)  

---

## 📌 Learning Outcomes  
- Implementing **JWT authentication** with cookies.  
- Creating **protected routes** in React Router.  
- Managing state globally using **React Context API**.  
- Handling **API requests** with loaders, empty states, and error states.  
- Building a **scalable component-based architecture** in React.  

---

## 🤝 Contributing  

Contributions, issues, and feature requests are welcome!  
Feel free to **fork** the project and submit a pull request.  

---

## 📜 License  

This project is for **educational purposes** and inspired by CCBP NxtWave assignments.  
