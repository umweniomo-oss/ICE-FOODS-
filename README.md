# ICE FOODS — Marketplace starter

A mobile-first frozen-food marketplace interface. The storefront UI, CSS and browser JavaScript are consolidated into one `index.html` file. Product photography is stored locally in `public/images/`.

## What's included in this revision

- Single-file HTML/CSS/JavaScript interface (`index.html`).
- Premium navy, ocean-blue and icy-blue visual direction.
- Six locally stored food photographs used in the hero and product cards.
- Responsive marketplace layout, category browsing, search, sorting, portion selectors (250 g, 500 g, 750 g and 1 kg), basket drawer and guest-checkout preview.
- Seller portal visual preview with sample content clearly marked as sample data.
- Motion and transitions with reduced-motion accessibility support.
- Capacitor configuration for a future Android build.
- Existing Supabase schema retained as an initial scaffold, not production-ready security configuration.

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Create a production web build:

```bash
npm run build
```

## Android preparation

After installing dependencies and confirming the web build:

```bash
npx cap add android
npx cap sync android
npx cap open android
```

Android Studio is required to build and sign the APK. The Android project is generated locally and is not included in this starter ZIP.

## Important current limitations

This revision is a visual and interaction prototype. Product data and displayed prices are illustrative sample content. It does not submit real orders, authenticate sellers/admins, persist products, upload product images to cloud storage, or send messages. The guest checkout form intentionally displays a preview-only notice and does not send customer details anywhere.

The next backend stage must implement Supabase Auth for protected seller/admin accounts, database policies, Storage permissions, validated guest-order submission through a server-side Edge Function, seller-specific sub-orders for mixed-seller carts, private seller messaging, and timestamp/status history. Do not use a Supabase service-role key in browser code. Only the public anon/publishable key may be used in the browser.

No real seller identities, administrator phone number, delivery coverage or delivery address has been invented. Configure those only when the business supplies the actual details.
