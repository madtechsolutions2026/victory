# Prompt for Antigravity

You are working on a static e-commerce site for "Victory Raw Products", a brand of natural fruit and vegetable powders. The whole site is in index.html (HTML, CSS and vanilla JS, no framework) plus an img/ folder. Open index.html and read it fully before changing anything.

## Goal
Replace every hand-drawn SVG illustration with realistic, natural-looking product photography, without breaking the scroll animation, cart, product sheet or checkout.

## Products (ids are used in the code, keep them unchanged)
papaya, lemon, abc (ABC juice: apple, beetroot, carrot with ginger and amla), moringa, ginger, onion, amla, beetroot.

## Images to create (save in img/)
For each product id:
1. `img/bowl-{id}.webp` – photorealistic studio shot: a heaped mound of that powder in a round wooden bowl, 3/4 front view, soft natural daylight, gentle shadow, clean off-white background, 1200x1000. The powder colour must be realistic for the real product (papaya: soft orange; lemon: pale yellow; abc: deep red-magenta; moringa: green; ginger: light tan; onion: pale cream; amla: olive tan; beetroot: deep magenta-red).
2. `img/fruit-{id}.png` – photorealistic cut-out of the fresh source ingredient on a TRANSPARENT background, 1000x1000 (papaya: whole and halved papaya with seeds; lemon: whole lemon and a slice with leaves; abc: apple, beetroot, carrot, ginger and amla together; moringa: moringa leaf sprig and drumsticks; ginger: ginger root with slices; onion: red onions, one halved; amla: three amla fruits with a leaf; beetroot: beetroot with leaves, one halved).
3. `img/bowl-{id}-cutout.png` – the same bowl as (1) but on a TRANSPARENT background, for the hero animation.

Generate these with your image generation tool. If transparency is not possible, generate on pure white and remove the background. Keep lighting and camera angle consistent across all 8 so the set looks like one photoshoot. Compress: webp quality ~80, png under 400 KB each.

## Code changes
The site is a single-page app with hash routes: #home, #shop, #shop-{category}, #p-{id} (product page), #cart, #checkout, #order-done, #about, #contact.
1. The image system is already wired for photos. In the script near the top there is `const PHOTOS=false;`. Once all images exist, set it to `true`. That makes:
   - `tile(p)` (shop cards, cart lines, checkout summary, product page main image) use `img/bowl-{id}.webp`;
   - the home hero banner use `img/bowl-{id}-cutout.png` for the bowl.
2. The hero fruit is still drawn by `fruit(p)` (SVG, using the `FRUIT` object). Change `fruit(p)` so that when PHOTOS is true it returns `<img src="img/fruit-{id}.png" alt="" style="width:100%;height:100%;object-fit:contain">`. It is used in the hero, category tiles, recipe cards and the product page "Ingredient" thumbnail.
3. The offer banner and About page call `bowlSvg(...)` directly; switch those to the photo too when PHOTOS is true.
4. Preload the 16 hero images (bowl cut-outs and fruit cut-outs) on the home page so the auto-playing banner never shows a blank frame.
5. Do not change product data, prices, routes, cart/checkout logic, localStorage keys, colours or fonts. Keep it a plain static site, no build step.

## Check before finishing
- Open index.html in the browser at 1280px and 390px wide. Let the home banner cycle through all 8 products and confirm the images swap cleanly with no blank frames.
- Add two products to the cart, change quantity, run checkout with test data, and confirm no console errors.
- Show me screenshots of the home banner (2 products), the shop page, a product page and the cart.


## Status (updated)
Done: all 8 bowl photos, all 8 bowl cut-outs, fruit cut-outs for papaya, lemon, abc, moringa, amla. PHOTOS is already true in index.html.
Still needed: img/fruit-ginger.png, img/fruit-onion.png, img/fruit-beetroot.png (same style as the other fruit cut-outs, transparent background, 1000x1000).
After creating them, add 'ginger','onion','beetroot' to the FRUITPH set near the top of the script in index.html. Change nothing else.
