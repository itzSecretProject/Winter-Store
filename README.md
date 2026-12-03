# Winter Store

Storefront for a made-up winter jacket brand, FRZN. React 18 and Vite, with a three.js snow background and GSAP scroll animations.

![Hero](screenshots/01-hero.png)

## What works

- Cart: add from the hero or any product card. Items are grouped by size and colour and saved in `localStorage`, so the cart is still there after a refresh.
- Languages: English, Spanish, French and German. The browser language is used first, and there is a switch in the header that remembers your choice.
- Images: local WebP files at the sizes they are shown, with a blurred placeholder while they load. `npm run images` downloads and rebuilds them.
- The WebGL background loads after the page, runs lighter on phones, and is replaced by a CSS gradient if reduced motion is on or WebGL fails.

![Cart](screenshots/03-cart.png)

<p>
  <img src="screenshots/04-mobile.png" width="32%" alt="Home on a phone" />
  <img src="screenshots/05-mobile-cart.png" width="32%" alt="Cart on a phone" />
</p>

## Run

```bash
npm install
npm run dev
npm run build
npm run shots   # retake the screenshots, needs the dev server running
```
