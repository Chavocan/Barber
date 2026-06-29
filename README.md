# Cutting Edge Supply Co. Functional E-commerce Prototype

A polished static storefront for barber/grooming goods: conditioners, scents, beard care, styling, bundles, account creation, and simple checkout.

## What works
- Responsive landing/storefront layout
- Product filters and sorting
- Search modal
- Product quick views
- Cart drawer with quantities, savings, subtotal
- Bundle add-to-cart
- Routine quiz
- Scent selector
- Demo account creation/login using localStorage
- Account dashboard with saved orders
- Checkout modal with customer/shipping details
- Demo order confirmation
- Netlify Forms-ready checkout capture
- Optional Stripe Payment Link handoff

## Important production note
The account system is a browser-only prototype. It is useful for UX testing, but it is not secure customer authentication. For a real store, connect the account UI to Supabase, Firebase Auth, Shopify Customers, WooCommerce, or another backend.

## Simple checkout options
1. **Demo mode:** saves orders locally and shows them in the account dashboard.
2. **Netlify Forms:** deploy to Netlify and the checkout form can be collected there.
3. **Stripe Payment Link:** paste your Stripe Payment Link into `STRIPE_PAYMENT_LINK` in `script.js`.

See `DEPLOY_TO_FREE_HOST.md` for free hosting steps.
