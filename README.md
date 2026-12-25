# JEZI-GROWTH

Static JEZI-GROWTH haircare website prepared for GitHub and Vercel.

## Structure

- `index.html` — approved homepage
- `css/styles.css` — homepage styles extracted from the approved homepage
- `app/products/` — individual product pages
- `app/css/` — styles for the individual product pages

This is a static website. It does not require a backend, database, model layer, controller layer, or server-side routing. Product navigation uses normal relative HTML links so it works in Visual Studio Code/local preview and on static hosting such as Vercel.


## Images

All website images are stored in the `images/` directory so they can be replaced without editing the HTML structure.

- `images/branding/logo.png` — site logo
- `images/branding/hero-products.png` — homepage promotional/hero image
- `images/products/` — the eight product images used by the homepage and individual product pages

### Replacing a product image
Replace the existing file in `images/products/` with your new image and keep the same filename. No HTML change is required.

### Adding a new product image
Add the image to `images/products/`, then add the corresponding product card/link and product page when the new product is introduced.
