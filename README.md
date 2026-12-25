# KANTO FINDS website

Single-page website for KANTO FINDS, a tindahan ng kape in New Cabalan, Olongapo City, Zambales, Philippines.

Built with [Astro](https://astro.build) and TypeScript. It compiles to static HTML with minimal JavaScript.

## Where to edit

| What to change | File |
| :------------- | :--- |
| Address, phone, email, social links, map coordinates, payment methods | [src/data/shop.ts](src/data/shop.ts) |
| Opening hours (drives the table and the open/closed status) | [src/data/shop.ts](src/data/shop.ts) |
| Menu items and prices | [src/data/shop.ts](src/data/shop.ts) |
| Newsletter signup endpoint | [src/data/shop.ts](src/data/shop.ts) |
| Page sections | [src/components/](src/components/) |
| Colors, spacing, layout | [src/styles/global.css](src/styles/global.css) |
| Open/closed logic, menu, and forms | [src/scripts/site.ts](src/scripts/site.ts) |

## Commands

Run these from the project root.

| Command | Action |
| :------ | :----- |
| `npm install` | Install dependencies |
| `npm run dev` | Start the dev server at `localhost:4321` |
| `npm run build` | Build the static site to `./dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run check` | Type-check Astro and TypeScript files |

## Notes

- The contact form opens the visitor's email app (`mailto:`). Nothing is stored on a server.
- Newsletter signup is not connected yet. Set `newsletterEndpoint` in [src/data/shop.ts](src/data/shop.ts) once a provider is chosen, and allow that origin in the host's security headers.
- Placeholder content to replace before launch: phone number, email, menu items and prices, and social links.
- Reviews link to the shop's Google Maps listing rather than showing copied reviews.
