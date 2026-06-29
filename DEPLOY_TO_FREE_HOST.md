# Cutting Edge Supply Co. deploy guide

This is a static HTML/CSS/JS site, so the fastest free host is Netlify Drop.

## Fastest deploy: Netlify Drop
1. Unzip this folder.
2. Go to Netlify Drop.
3. Drag the entire unzipped `cutting-edge-wow-site` folder into the drop zone.
4. Netlify gives you a live URL.
5. Rename the site in Netlify settings if needed.

The checkout form includes `data-netlify="true"` and a hidden `form-name`, so Netlify can collect orders when the site is deployed there.

## GitHub Pages
1. Create a GitHub repo.
2. Upload `index.html`, `styles.css`, `script.js`, `_redirects`, `netlify.toml`, and these docs.
3. Go to Settings → Pages.
4. Publish from the main branch root.

GitHub Pages will host the static site, but it will not process Netlify Forms. The local demo checkout will still work in the browser.

## Vercel
1. Create a Vercel account.
2. Import the repo or use Vercel CLI.
3. Project type: static.
4. Output/build settings: no build command needed.

## Turning checkout into real payments
Open `script.js` and find:

```js
const STRIPE_PAYMENT_LINK = '';
```

Paste a Stripe Payment Link URL between the quotes. Then the checkout payment dropdown can hand off to Stripe.

For production customer accounts, replace the localStorage demo account logic with Supabase, Firebase Auth, Shopify Customers, WooCommerce, or another backend. Static localStorage accounts are only for demo/prototype use.
