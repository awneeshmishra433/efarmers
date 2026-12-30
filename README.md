# 🌾 e-farmers

A full-stack MERN e-commerce platform that connects farmers directly with buyers — no middlemen involved. Alongside a standard shopping experience (seeds, fertilizers, pesticides, and fresh produce), e-farmers includes a dedicated **Government Schemes & Subsidies** section to help farmers discover and apply for the support they're entitled to.

The project is split into three independent apps that share one backend:

| App | Description | Live URL | Hosting |
|---|---|---|---|
| `frontend` | Customer-facing storefront — browsing, cart, checkout, schemes, auth | [efarmers-three.vercel.app](https://efarmers-three.vercel.app/) | Vercel |
| `admin` | Admin dashboard — product, inventory, and order management | [efarmers-admin.vercel.app](https://efarmers-admin.vercel.app/) | Vercel |
| `backend` | REST API — auth, products, cart, orders, and payments | [efarmers-vosz.onrender.com](https://efarmers-vosz.onrender.com/) | Render |

> **Note:** The backend runs on Render's free tier, so the first request after a period of inactivity may take ~30 seconds to wake up.

---

## 🌐 Live Deployment

- **Storefront:** https://efarmers-three.vercel.app/
- **Admin Dashboard:** https://efarmers-admin.vercel.app/
- **Backend API:** https://efarmers-vosz.onrender.com/

Pushes to `main` automatically redeploy the affected apps on **Vercel** (`frontend`, `admin`) and **Render** (`backend`).

---

## 📸 Preview

**Home**
![Home page](screenshots/01-home.jpg)

**Product Catalog**
![Collection page](screenshots/02-collection.jpg)

**Government Schemes**
![Government schemes page](screenshots/03-schemes.png)

**Subsidy Details**
![Subsidy details page](screenshots/04-subsidies.png)

**Cart & Promo Checkout**
![Shopping cart page](screenshots/05-cart.png)

---

## ✨ Features

- **Direct farmer-to-buyer marketplace** — seeds, fertilizers & pesticides, and fresh produce (cereals, vegetables), listed without intermediaries
- **Government Schemes & Subsidies** — browse active schemes like PM-KISAN, Pradhan Mantri Fasal Bima Yojana, Agriculture Infrastructure Fund, and PM-RKVY, with details, applications, and downloadable info
- **JWT-based authentication** — separate token flows for regular users and admins (7-day expiry, structured admin payload), with password change/reset support
- **CORS-restricted API** — backend accepts requests only from configured frontend and admin origins with credentials enabled
- **Product catalog** — category filters, search, ratings, and related product suggestions
- **Cart & checkout** — persistent per-user cart with add/update/fetch endpoints
- **Multiple payment options** — Cash on Delivery, Stripe, and Razorpay, with server-side order verification for both gateways
- **Admin dashboard** — add/remove products (with multi-image upload via Cloudinary), view and update order status across all customers
- **Discount codes & newsletter signup** on the storefront
- **Responsive UI** built with React, React Router, and Tailwind CSS

---

## 🛠️ Tech Stack

**Frontend & Admin**
- React 18 + Vite
- React Router DOM
- Tailwind CSS
- Axios
- React Toastify (notifications)
- Framer Motion, Lucide React (frontend only)

**Backend**
- Node.js + Express
- MongoDB with Mongoose
- JSON Web Tokens (JWT) for authentication
- bcrypt for password hashing
- Multer + Cloudinary for image uploads/storage
- Stripe & Razorpay for payments
- Vitest + Supertest + mongodb-memory-server for testing

**Deployment**
- **Frontend & Admin:** Vercel (`vercel.json` SPA rewrites)
- **Backend:** Render (Node web service; `Dockerfile` also included for container deployments)
- **Database & Media:** MongoDB Atlas & Cloudinary

---

## 📁 Project Structure

```
efarmers/
├── admin/                  # Admin dashboard (React + Vite)
│   └── src/
│       ├── components/
│       └── pages/          # Add, List, Orders
├── backend/                 # REST API (Node + Express)
│   ├── config/              # MongoDB & Cloudinary connections
│   ├── controllers/         # user, product, cart, order logic
│   ├── middleware/          # auth, adminAuth, multer
│   ├── models/               # user, product, order schemas
│   ├── routes/               # /api/user, /api/product, /api/cart, /api/order
│   └── tests/                # Vitest test suites
└── frontend/                 # Customer storefront (React + Vite)
    └── src/
        ├── components/       # Navbar, Hero, Footer, ProductsItem, etc.
        └── pages/             # Home, Collection, Product, Cart, Orders,
                                # Schemes, About, Contact, Login...
```

---

## 🔑 API Overview

All routes are prefixed with `/api`.

| Resource | Endpoint | Method | Access |
|---|---|---|---|
| User | `/user/register` | POST | Public |
| User | `/user/login` | POST | Public |
| User | `/user/admin` | POST | Public (admin credentials) |
| User | `/user/forgot` | POST | Public |
| Product | `/product/list` | GET | Public |
| Product | `/product/single` | POST | Public |
| Product | `/product/add` | POST | Admin |
| Product | `/product/remove` | POST | Admin |
| Cart | `/cart/add` | POST | Authenticated user |
| Cart | `/cart/update` | POST | Authenticated user |
| Cart | `/cart/get` | POST | Authenticated user |
| Order | `/order/place` | POST | Authenticated user (COD) |
| Order | `/order/stripe` | POST | Authenticated user |
| Order | `/order/razorpay` | POST | Authenticated user |
| Order | `/order/userorders` | POST | Authenticated user |
| Order | `/order/verifyStripe` | POST | Authenticated user |
| Order | `/order/verifyRazorpay` | POST | Authenticated user |
| Order | `/order/list` | POST | Admin |
| Order | `/order/status` | POST | Admin |

Authenticated requests pass the JWT in a `token` header (admin routes also accept `Authorization: Bearer <token>`).

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- A MongoDB database (local or Atlas)
- Cloudinary account (for product image storage)
- Stripe and/or Razorpay account (for online payments — optional if only using COD)

### 1. Clone the repository
```bash
git clone https://github.com/awneeshmishra433/efarmers.git
cd efarmers
```

### 2. Backend setup
```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (see `backend/.env.example`) with:
```env
PORT=4000
# Omit '/ecommerce' and query parameters — backend/config/mangodb.js appends '/ecommerce' automatically
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>
JWT_SECRET=your_jwt_secret
ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key
STRIPE_SECRET_KEY=your_stripe_secret_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
FRONTEND_URL=http://localhost:5173
ADMIN_URL=http://localhost:5174
```

Run the API:
```bash
npm run server   # starts with nodemon (dev)
# or
npm start        # plain node
```

### 3. Frontend setup
```bash
cd ../frontend
npm install
npm run dev
```

### 4. Admin panel setup
```bash
cd ../admin
npm install
npm run dev
```

Each app runs on its own Vite dev server by default — check the terminal output for the local URL, and make sure the frontend/admin API base URLs point to your running backend (`http://localhost:4000` by default).

---

## 🧪 Testing

The backend includes a Vitest test suite (using an in-memory MongoDB instance, so no live database is needed):
```bash
cd backend
npm test
```

---

## 👥 Team

| Name | Role |
|---|---|
| Awneesh Mishra | Co-Founder |
| Atinsh Sharma | Marketing Head |
| Ansh | CTO |
| Anuj Kumar | Operations Manager |

---

## 📬 Contact

For queries, reach out at **e-farmers059@gmail.com**.

---

## 📄 License

No license has been specified for this project yet.
