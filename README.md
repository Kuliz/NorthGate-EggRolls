# Northgate Egg Rolls
A static ordering website for Northgate Gardens Complex, Zambia. No accounts, database or paid hosting required.

## Publish on GitHub Pages
1. Extract the ZIP. Create a new GitHub repository (e.g. northgate-egg-rolls).
2. Upload all extracted files and the assets folder directly to the repository root (index.html must be at the root). Commit to main.
3. Open Settings > Pages. Under Build and deployment select Deploy from a branch, main, / (root), then Save.
4. Open the published URL shown by GitHub Pages. Test an order on your phone before sharing the link.

## Business settings
Edit config.js: K35 per roll, WhatsApp 260772848591, opening at 08:00 (closing time unspecified), delivery/pickup, cash/mobile money, delivery fee unknown. Set deliveryFee to 0 for free delivery or a number for a fixed fee. Set maxQuantity as desired. Change hours to the confirmed schedule. Colors are in style.css. The hero is an illustration, not a product photograph.

## Order flow and PWA
Customers choose quantity, fulfillment, name, address for delivery, payment preference and optional notes, then confirm the complex restriction. WhatsApp opens with an encoded order message; customers must tap Send. Seller confirms stock, fees, time and payment. No online payment or automatic stock tracking. The site is public; the complex restriction is a customer declaration, not access control. No customer data is stored by the website.
Install on supported browsers using the install button or browser menu. On iPhone use Safari > Share > Add to Home Screen. HTTPS is required for the service worker (GitHub Pages provides it). Offline browsing works after a successful initial visit; sending WhatsApp orders needs internet. For local testing run `python -m http.server 8000` in this folder and open http://localhost:8000. When changing assets, increment the cache version in sw.js.
