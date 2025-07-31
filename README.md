# 🛒 Shopping Cart Web App

A minimal e-commerce web app where users can sign up, log in, add items to a cart, and place orders. Built with:

- 💻 Backend: Golang (Gin + GORM + SQLite)
- 🌐 Frontend: React.js + Tailwind CSS
- 📬 API Testing: Postman (Collection included)

---

## 📁 Project Structure

```
/shopping-cart/
├── backend/
│   ├── main.go
│   ├── config/
│   ├── controllers/
│   ├── models/
│   └── routes/
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
├── postman/
│   └── Shopping-Cart-API.postman_collection.json
└── README.md
```

---

## 🚀 Setup Instructions

### ⚙️ Backend (Go + Gin)

1. Navigate to backend folder:
   ```bash
   cd backend
   ```

2. Run the API:
   ```bash
   go mod tidy
   go run main.go
   ```

3. The server starts at: `http://localhost:8080`

---

### 🌐 Frontend (React)

1. Navigate to frontend folder:
   ```bash
   cd frontend
   ```

2. Install dependencies and run:
   ```bash
   npm install
   npm run dev
   ```

3. Open: `http://localhost:5173`

---

## 📮 Postman Collection

Path: `/postman/Shopping-Cart-API.postman_collection.json`

### 🔐 Environment Variables (Postman)

| Variable   | Description            | Example                          |
|------------|------------------------|----------------------------------|
| `base_url` | Base API URL           | `http://localhost:8080`          |
| `token`    | Login token (JWT/UUID) | Set dynamically on login success |

### ✅ Postman Flow

1. **Create User** – `POST /users`
2. **Login** – `POST /users/login` → sets `{{token}}`
3. **Add Item** – `POST /items`
4. **List Items** – `GET /items`
5. **Add to Cart** – `POST /carts` *(Authorization required)*
6. **View Cart** – `GET /carts` *(Authorization required)*
7. **Place Order** – `POST /orders` *(Authorization required)*
8. **View Orders** – `GET /orders` *(Authorization required)*

---

## 🧑‍💻 Features

- 🧾 Signup/Login with unique token generation
- ➕ Add items to inventory
- 🛒 Add items to cart
- ✅ Place orders
- 📋 View order history
- 🔒 All cart/order routes require a valid login token

---

## 📸 UI Overview

- **Login Page**: Secure login with alert on invalid credentials
- **Items Page**:
  - Lists available items
  - ➕ Add to cart
  - ✅ Checkout
  - 🛒 View Cart
  - 📋 Order History (alert-based)

---

## 🧪 Testing

- Postman collection includes all requests
- Token is auto-saved after login for seamless API testing
- Example token: `df44f7b9-aa8b-415d-b865-59bc6048057e`

---

## 📝 Notes

- No inventory/stock tracking (per spec)
- SQLite used for simplicity
- CORS enabled for `http://localhost:5173`

---

## 📤 Submission

After pushing everything to GitHub, submit your repo link via the provided form.

Good luck! 🎯
