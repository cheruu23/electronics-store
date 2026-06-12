<div align="center">

# 🛒 Electronics Store

### A full-stack e-commerce platform built with the MERN stack

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

[Live Demo](#-live-demo) · [Report Bug](https://github.com/cheruu23/electronics-store/issues) · [Request Feature](https://github.com/cheruu23/electronics-store/issues)

</div>

---

## 📸 Screenshots

<div align="center">
  <img src="docs/screenshots/home.png" alt="Home page" width="800" />
  <br /><br />
  <img src="docs/screenshots/products.png" alt="Products page" width="800" />
  <br /><br />
  <img src="docs/screenshots/cart.png" alt="Cart & checkout" width="800" />
  <br /><br />
  <img src="docs/screenshots/admin.png" alt="Admin dashboard" width="800" />
</div>

> 💡 Add real screenshots to `docs/screenshots/` once you build the UI — visuals boost recruiter click-through by 3x.

---

## ✨ Features

### 🛍️ Customer
- 🔐 **Secure authentication** — JWT (access + refresh tokens) in httpOnly cookies
- 🔍 **Smart search & filters** — search by name, filter by category/price, sort, paginate
- 🛒 **Persistent cart** — Zustand + localStorage, never lose items on refresh
- 💳 **Stripe checkout** — test mode, real PaymentIntent flow, webhook-confirmed orders
- 📱 **Fully responsive** — works on phone, tablet, desktop
- 👤 **User profile** — view order history, manage account

### 🛠️ Admin
- 📊 **Sales dashboard** — revenue, orders, top products (Recharts)
- 📦 **Product management** — CRUD with Cloudinary image uploads
- 👥 **User management** — promote/demote roles
- 🚚 **Order management** — view, update status (pending → shipped → delivered)

### 🔒 Security & Best Practices
- Passwords hashed with **bcrypt** (10 rounds)
- httpOnly cookies — **XSS-proof** token storage
- CORS locked to client origin
- Helmet security headers
- Zod runtime validation on every request body
- Role-based access control middleware

---

## 🧱 Tech Stack

**Frontend** — Vite, React 18, TypeScript, TailwindCSS, React Router, Zustand, React Query, Axios, Stripe.js, React Hot Toast

**Backend** — Node.js, Express, TypeScript, Mongoose, JWT, bcrypt, Cloudinary, Stripe SDK, Zod, Helmet, Morgan

**Infrastructure** — MongoDB Atlas, Cloudinary, Stripe (test mode), Vercel (frontend), Render (backend)

---

## 🗂️ Project Structure

```
electronics-store/
├── client/                    # Vite + React frontend
│   ├── public/
│   ├── src/
│   │   ├── api/               # axios setup + endpoints
│   │   ├── components/        # reusable UI
│   │   │   ├── ui/            # Button, Input, Modal
│   │   │   ├── layout/        # Navbar, Footer, AdminLayout
│   │   │   └── product/       # ProductCard, ProductGrid
│   │   ├── pages/             # route-level pages
│   │   ├── store/             # Zustand stores (cart, auth)
│   │   ├── hooks/             # custom hooks
│   │   ├── lib/               # utils
│   │   ├── types/             # shared TS types
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── .env.example
│   └── package.json
│
├── server/                    # Express API
│   ├── src/
│   │   ├── config/            # env, db, cloudinary
│   │   ├── controllers/       # route handlers
│   │   ├── middleware/        # auth, errors, upload
│   │   ├── models/            # Mongoose schemas
│   │   ├── routes/            # Express routers
│   │   ├── utils/             # helpers (jwt, catchAsync)
│   │   ├── app.ts
│   │   └── server.ts
│   ├── .env.example
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+ ([download](https://nodejs.org/))
- **npm** 9+ (bundled with Node)
- **MongoDB Atlas** account — [free tier](https://www.mongodb.com/cloud/atlas)
- **Cloudinary** account — [free tier](https://cloudinary.com/)
- **Stripe** account (test mode) — [sign up](https://dashboard.stripe.com/register)

### 1️⃣ Clone the repository

```bash
git clone https://github.com/cheruu23/electronics-store.git
cd electronics-store
```

### 2️⃣ Install dependencies

```bash
# Install server deps
cd server
npm install

# Install client deps
cd ../client
npm install
```

### 3️⃣ Set up environment variables

**Server** — create `server/.env`:
```env
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:5173

MONGODB_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/electronics-store

JWT_ACCESS_SECRET=generate-a-long-random-string-here
JWT_REFRESH_SECRET=generate-a-different-long-random-string-here
ACCESS_TOKEN_TTL=15m
REFRESH_TOKEN_TTL=7d

CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
```

**Client** — create `client/.env`:
```env
VITE_API_URL=http://localhost:5000/api
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_xxx
```

> 🔑 Generate secrets with: `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"`

### 4️⃣ Run the app

```bash
# Terminal 1 — start backend (http://localhost:5000)
cd server
npm run dev

# Terminal 2 — start frontend (http://localhost:5173)
cd client
npm run dev
```

Open **http://localhost:5173** in your browser. 🎉

---

## 🧪 Test Cards (Stripe)

Use these in **test mode** only:

| Card | Result |
|---|---|
| `4242 4242 4242 4242` | ✅ Success |
| `4000 0000 0000 0002` | ❌ Declined |
| `4000 0025 0000 3155` | 🔐 Requires 3D Secure |

Use any future expiry date, any 3-digit CVC, any postal code.

---

## 📚 API Reference

Base URL: `http://localhost:5000/api`

### Auth
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/auth/register` | Register new user | ❌ |
| POST | `/auth/login` | Login, sets httpOnly cookies | ❌ |
| POST | `/auth/logout` | Clear cookies | ✅ |
| POST | `/auth/refresh` | Get new access token | 🍪 |
| GET | `/auth/me` | Get current user | ✅ |

### Products
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/products` | List products (search, filter, paginate) | ❌ |
| GET | `/products/:id` | Get single product | ❌ |
| POST | `/products` | Create product | 👑 admin |
| PUT | `/products/:id` | Update product | 👑 admin |
| DELETE | `/products/:id` | Delete product | 👑 admin |

### Orders
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/orders` | Create order (after Stripe) | ✅ |
| GET | `/orders/my` | Current user's orders | ✅ |
| GET | `/orders` | All orders | 👑 admin |
| PATCH | `/orders/:id/status` | Update order status | 👑 admin |

> Full OpenAPI spec coming soon in [`docs/api.md`](docs/api.md)

---

## 🚢 Deployment

### Frontend → Vercel
1. Push to GitHub
2. Import repo on [vercel.com](https://vercel.com)
3. Set root directory to `client`
4. Add env vars from `client/.env`
5. Deploy ✅

### Backend → Render
1. New → Web Service → connect repo
2. Root directory: `server`
3. Build: `npm install && npm run build`
4. Start: `npm start`
5. Add env vars from `server/.env`
6. Deploy ✅

### MongoDB
- Create free M0 cluster on [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- Whitelist Render's IP (or `0.0.0.0/0` for dev)
- Copy connection string to `MONGODB_URI`

---

## 🗺️ Roadmap

- [x] Project scaffold (Vite + Express + TS)
- [x] MongoDB + Cloudinary + Stripe configs
- [ ] Stage 2 — User auth (JWT + cookies)
- [ ] Stage 3 — Product CRUD + uploads
- [ ] Stage 4 — Public shop + search/filter
- [ ] Stage 5 — Persistent cart
- [ ] Stage 6 — Stripe checkout
- [ ] Stage 7 — Admin dashboard
- [ ] Stage 8 — Polish + tests + deploy

---

## 🤝 Contributing

This is a portfolio project, but feedback is welcome!

1. Fork the repo
2. Create your feature branch (`git checkout -b feat/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feat/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

---

## 👤 Author

**cheruu23**

- GitHub: [@cheruu23](https://github.com/cheruu23)
- LinkedIn: [Add your LinkedIn](https://linkedin.com)
- Portfolio: [Add your portfolio URL](https://yourdomain.com)

---

## 🙏 Acknowledgments

- [Tailwind CSS](https://tailwindcss.com/) for the styling system
- [Stripe](https://stripe.com/) for the best payments DX on the planet
- [Cloudinary](https://cloudinary.com/) for painless image hosting
- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) for the free tier that just works

---

<div align="center">
  <sub>Built with ❤️ and a lot of coffee. If this helped you, drop a ⭐ on the repo!</sub>
</div>
