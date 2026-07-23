# website-# LUMORA — Elevate Your Everyday

A complete, full-stack-feeling demo e-commerce storefront for a premium lifestyle & tech brand, built with **React + Vite + Tailwind CSS + React Router**. All data is mocked and all "backend" behaviour (auth, cart, wishlist, orders) runs entirely in the browser via `localStorage` — there is no real server, database, or payment processor.

---

## ✨ What's inside

- **Storefront** — homepage, shop with search/filter/sort, product details, cart, wishlist, checkout, order confirmation
- **Demo authentication** — signup/login backed by `localStorage` (⚠️ not secure — see note below), guest checkout
- **Customer dashboard** — profile, order history with status timeline, wishlist, account settings
- **Admin console** at `/admin` — revenue/orders charts (Recharts), product CRUD (in-memory), order list, mock user table
- **Dark / light theme**, persisted to `localStorage`
- **Toast notifications**, modals, empty states, loading states
- **SEO basics** — per-page titles/descriptions, Open Graph tags, `robots.txt`, `sitemap.xml`, favicon

## ⚠️ Important demo disclaimers

- **Authentication is not production-grade.** Accounts and passwords are stored in plain text in your browser's `localStorage`. Never reuse a real password here, and never ship this auth pattern to production — a real app needs a backend, hashed & salted passwords, HTTPS, and server-issued sessions.
- **No real payments are processed.** Checkout is a simulated flow — Cash on Delivery, UPI, and Card are all demo-only options.
- **Data doesn't sync across devices/browsers** — everything lives in that one browser's `localStorage`, so clearing site data resets the store.

---

## 1. Install dependencies

You'll need [Node.js](https://nodejs.org) 18+ installed. From the project folder:

```bash
npm install
```

## 2. Run it locally

```bash
npm run dev
```

This starts Vite's dev server (usually at `http://localhost:5173`) with hot reload.

## 3. Build for production

```bash
npm run build
```

This outputs a static, production-optimized build to the `dist/` folder. You can preview it locally with:

```bash
npm run preview
```

## 4. Deploy it online (beginner-friendly)

The build is a static site (just `dist/`), so any static host works. Two easy, free options:

### Option A — Vercel
1. Push this project to a GitHub repository.
2. Go to [vercel.com](https://vercel.com), sign in, and click **New Project**.
3. Import your repo. Vercel auto-detects Vite — leave the defaults (Build Command: `npm run build`, Output Directory: `dist`).
4. Click **Deploy**. You'll get a live `*.vercel.app` URL in about a minute.

### Option B — Netlify
1. Push this project to GitHub (or drag-and-drop the `dist/` folder after running `npm run build`).
2. Go to [netlify.com](https://netlify.com) → **Add new site** → **Import an existing project**.
3. Set Build Command to `npm run build` and Publish Directory to `dist`.
4. Click **Deploy site**.

> Because this app uses client-side routing (React Router), if you deploy somewhere else, make sure your host redirects all unknown routes to `index.html` (a SPA fallback). Vercel and Netlify handle this automatically for Vite projects.

## 5. Connect a custom domain

Both Vercel and Netlify let you do this from the dashboard:
1. Buy a domain from any registrar (Google Domains, Namecheap, GoDaddy, etc.).
2. In your Vercel/Netlify project settings, go to **Domains** → **Add Domain**, and enter your domain.
3. The dashboard will show you DNS records (usually a `CNAME` or `A` record) to add at your domain registrar.
4. Add those records in your registrar's DNS settings. Propagation usually takes a few minutes to a few hours.
5. Once verified, your site will be live at your custom domain with automatic HTTPS.

## 6. Make the site discoverable on Google

1. **Update the placeholder URLs.** Before going live, replace every `https://www.lumora.demo/` reference in `index.html`, `public/robots.txt`, and `public/sitemap.xml` with your real domain.
2. **Submit to Google Search Console:**
   - Go to [search.google.com/search-console](https://search.google.com/search-console).
   - Add your domain as a property and verify ownership (DNS record or HTML file method — Search Console walks you through it).
   - Under **Sitemaps**, submit `https://yourdomain.com/sitemap.xml`.
   - Use **URL Inspection** → **Request Indexing** for your homepage to speed things up.
3. **Let it index.** Google typically crawls a new small site within a few days to a couple of weeks. Sharing the link (social media, backlinks) speeds discovery.
4. The site already ships with SEO fundamentals: unique `<title>`/meta description per page (`src/hooks/usePageMeta.js`), Open Graph tags, a favicon, `robots.txt`, and `sitemap.xml` — update the sitemap if you add new pages.

---

## Demo credentials & coupons

- **Login:** there are no seeded accounts — click **Sign Up** to create one (stored locally), or use **Continue as Guest**.
- **Coupon codes** (on the Cart page): `LUMORA10` (10% off), `WELCOME500` (₹500 off)
- **Admin console:** visit `/admin` directly — it's not gated behind login in this demo.

## Project structure

```
lumora/
├── public/               robots.txt, sitemap.xml, favicon
├── src/
│   ├── components/       Navbar, Footer, ProductCard, CartDrawer, Modal, etc.
│   ├── context/          Auth, Cart, Wishlist, Orders, Theme, Toast (React Context + localStorage)
│   ├── data/             mock products, categories, admin mock data
│   ├── hooks/            usePageMeta (per-page SEO)
│   ├── lib/               localStorage helper
│   ├── pages/             route-level pages (Home, Shop, Cart, Checkout, ...)
│   │   ├── admin/         /admin/* pages
│   │   └── dashboard/     /dashboard/* pages
│   ├── App.jsx            route definitions
│   └── main.jsx            entry point
├── index.html
├── tailwind.config.js
└── package.json
```

Built with React, Vite, Tailwind CSS, React Router, lucide-react icons, and Recharts.
