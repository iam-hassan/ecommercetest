# ecommercetest

![React](https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=black)
![Redux Toolkit](https://img.shields.io/badge/Redux-Toolkit-764ABC?logo=redux&logoColor=white)
![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Web3](https://img.shields.io/badge/MetaMask-Wallet%20ready-F6851B?logo=metamask&logoColor=white)

A full-stack ecommerce application with a React + Redux Toolkit storefront, an Express/MongoDB API, multi-role dashboards, integrated payments, and a MetaMask wallet layer for crypto checkout flows.

## Features

- **Storefront** — product catalogue, categories, banners, search, carousels, and product detail pages.
- **Cart & checkout** — persistent cart state, address selection, delivery details, and order placement.
- **Authentication** — JWT auth with `httpOnly` cookies for customers, admins, dispatchers, and other roles.
- **Payments** — Stripe and Paytm server-side payment controllers, with Cash on Delivery and manual orders.
- **Multi-role APIs** — separate models and controllers for admins, warehouses, dispatchers, leads, banners, notifications, and business info.
- **Wallet integration** — MetaMask connect, network detection/switching (Ethereum, Polygon, Goerli, Mumbai), balance updates, and transaction lifecycle states. See [`WALLET_README.md`](./WALLET_README.md).
- **Cloud media** — Cloudinary uploads for product images and files.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React (Create React App), Redux Toolkit, React Router, Reactstrap/Bootstrap, Chartist, Framer-style animations |
| Backend | Node.js, Express, Mongoose, JWT, bcrypt, Multer, SendGrid, Stripe, Paytm |
| Web3 | ethers.js, `@web3-react/core`, `@web3-react/injected-connector` |
| Database | MongoDB |

## Getting started

### 1. Install

```bash
npm install
```

### 2. Configure the API

Copy the example config and fill in your values:

```bash
copy api\config\config.env.example api\.env   # Windows
cp api/config/config.env.example api/.env     # macOS / Linux
```

At minimum set:

```env
PORT=4000
MONGO_URI=mongodb://127.0.0.1:27017/ecommerce
JWT_SECRET=change-me
JWT_EXPIRE=7d
COOKIE_EXPIRE=5
STRIPE_API_KEY=...
STRIPE_SECRET_KEY=...
```

The example file also documents optional keys for Cloudinary, SendGrid, Twilio, PayPal, AWS S3, Redis, Sentry, and analytics.

### 3. Run both servers

```bash
npm start
```

This uses `concurrently` to launch:

- **API:** `node ./api/server.js` on `http://localhost:4000`
- **React app:** `react-scripts start` on `http://localhost:3000`

Run them individually with `npm run server` and `npm run client`.

### Production build

```bash
npm run build
```

Client build output goes to `build/`; `netlify.toml` is included for Netlify deployments.

## Wallet integration

The wallet layer lives in the React app and Redux store. `WALLET_README.md` documents the state shape, supported networks, event listeners, and UI notifications. In short:

1. Connect MetaMask from the header.
2. The app restores a prior connection, detects the current chain, and prompts to switch if unsupported.
3. Transactions surface pending, success (with explorer link), or error notifications.

## Project structure

```text
ecommercetest/
├── api/
│   ├── config/          # DB config + config.env.example
│   ├── controllers/     # order, payment, product, user
│   ├── models/          # 20+ Mongoose schemas
│   ├── routes/
│   ├── server.js / app.js
│   └── data/            # seed JSON files
├── src/                 # React app (components, pages, Redux store, wallet)
├── public/
├── netlify.toml
├── WALLET_README.md
└── package.json
```

## Notes

- `api/.env` is checked into the repository from development; rotate any live keys before production use.
- The CRA dev server uses `--openssl-legacy-provider` in the npm scripts for compatibility with newer Node.js versions.
- `npm test` is mapped to `react-scripts eject` in the original project; run tests directly with `npx react-scripts test` if needed.
