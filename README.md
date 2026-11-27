# SHABZY Website

A responsive, static storefront for SHABZY with product categories, a persistent multi-item cart, WhatsApp order handoff, and a shisha rental quote form.

## Live site
https://bigopeforce-bit.github.io/shabzy-website/

## Preview
Open `index.html` in a modern browser. No build step or server is required. Internet access is needed for Google Fonts and WhatsApp.

## Publish
This repo deploys automatically to GitHub Pages. Every push to `main` runs the `peaceiris/actions-gh-pages` action (MIT) to publish the site to the `gh-pages` branch. You can also copy `index.html`, `styles.css`, and `script.js` to any other static host — keep all three files in the same directory.

## Customize
- WhatsApp number: change `WHATSAPP_NUMBER` in `script.js` (international format, digits only). It also appears in `index.html`.
- Products: edit the `products` array in `script.js`. Each product needs a unique `id`, `name`, `category` (`drinks` or `accessories`), `description`, and `symbol`.
- Prices: intentionally not displayed; the site tells customers prices and availability are confirmed on WhatsApp.
- Business text, branding, and sections: edit `index.html`.
- Colors/layout: edit CSS variables at the top of `styles.css`.

## Important
This is a front-end only website. It does not process payments or store orders on a server. Cart contents are saved in the visitor's browser using localStorage. Orders and rental requests are sent to WhatsApp for manual confirmation. Add real product photography and confirmed delivery/rental policies before promoting the site.
