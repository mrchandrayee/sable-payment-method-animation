# SABLE Checkout — Payment Method Animation

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/sable-payment-method-animation/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive, dependency-free checkout component reconstructed from the supplied 5.83-second screen recording.

## Recreated interface
- Dark browser-style header and “Payment Method Animation” title
- SABLE Checkout progress: Your bag → Delivery → Payment
- Blue-gradient reserve bank card with chip, cardholder, number and expiry
- Card back with magnetic strip and CVC signature field
- Order summary: Reserve membership $1,180, priority delivery included, estimated tax $68, total $1,248
- Payment form with cardholder, card number, expiry, CVC, save-card checkbox
- PCI-DSS / TLS reassurance copy
- Three code preview panels representing index.html, style.css and app.js

## Interactions
- Card number, name and expiry update the card preview live
- Focusing CVC flips the card to its back; leaving CVC flips it to the front
- CVC and card-number input are digit-limited and formatted
- Basic client-side validation
- Pay button animates a short processing state
- Demo number `4242 4242 4242 4242` succeeds
- Demo number `4000 0000 0000 0002` declines
- Success / decline screens include a glowing card and reset action

## Run
No dependencies or build tools. Extract the ZIP and open `index.html` in a modern browser.

Or run `python3 -m http.server 8000` and visit http://localhost:8000.

## Source fidelity
The recording visibly shows fragments of the original HTML/CSS/JS. Readable details reproduced in the code preview and implementation include `.card-slot`, `.card`, `.glow.glow--ok`, `.card__tilt`, `.card__inner`, front/back card faces, `autocomplete="cc-number"`, `inputmode="numeric"`, a spread-shadow green halo (`0 0 26px 4px #1fb573` and `0 0 62px 18px #1fb573`), engraved text shadow, measuring an untransformed slot with `getBoundingClientRect()`, clamping the growth factor, and flipping to the back on CVC focus. The video does not show the complete original source files, so the project is a functional reconstruction—not an exact extraction of unseen repository code.

## Payment safety
All payment handling is simulated in the browser. No card data is transmitted, stored, or charged. Do not enter real card details.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
