# HABITEX — Real Estate Discovery UI

A React + Vite responsive real-estate frontend inspired by the structure of the Indian Homes reference site, redesigned with HABITEX branding.

## Run locally

1. Install Node.js (LTS recommended).
2. Extract the `HABITEX` folder.
3. Open a terminal inside the folder and run:

   ```bash
   npm install
   npm run dev
   ```

4. Open the local URL printed by Vite (usually http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

## Included

- Responsive landing page with animated hero, navigation and sections.
- Buy / Rent / Commercial search tabs, locality, property type and budget filters.
- Property cards with detail modal and wishlist interactions.
- Explore page with live client-side filtering.
- Saved properties page.
- About and Contact pages.
- Contact form and property-listing enquiry forms with front-end confirmation.
- Responsive mobile navigation and reduced-motion accessibility support.

## Important implementation notes

- Listings are illustrative demo records in `src/main.jsx`; they are not live or verified properties.
- Forms currently show front-end confirmation only. Connect an API/backend and database before accepting real enquiries or listings.
- Wishlist state is held in React memory and resets on refresh. Add persistent storage or user accounts for production.
- Property photography is loaded from Unsplash URLs and therefore requires an internet connection.
- Replace placeholder contact details with verified business contact information before deployment.
