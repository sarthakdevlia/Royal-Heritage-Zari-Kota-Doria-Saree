# Fardeen Handloom · Royal Heritage Zari Kota Doria · demo website (v7)

A static boutique site: no build step, no server, no database. Built by SD Ventures following `docs/WEBSITE_GUIDE.md` in the AI-SaaS repository.

## Open it

Double-click `index.html`. It works without internet: the libraries are in `assets/vendor/`, the fonts are inside `assets/fonts.css`.

## Fill in the shop's details

At the top of the script in `index.html`, fill `SHOP`: name, the wordmark (`mark`), the line under it (`tagline`), WhatsApp number (digits with country code), address, Google Maps search text and hours. Blank fields show "ask on WhatsApp" instead.

## Add a saree

1. Put the photo in `assets/img/`, for example `saree-105-indigo-leheriya.jpg` (about 1200 pixels wide).
2. Add one line to `CATALOG` in `index.html`. `parts` are optional: each is a focus point (`x`, `y` from 0 to 1 across the photo) and a zoom `z`; they become the small Body / Border / Pallu swatches, and the part marked `zoom: 1` is the close-up laid over the photograph.

Do not write a price unless Irfan bhai gives it.

## What the site has

- [x] Header: "Fardeen Handloom" in the middle with "Royal Heritage Zari Kota Doria" beneath, the menu split either side
- [x] The making: six full-screen photographs of handloom weaving rising one over the other as you scroll, ending on his saree
- [x] Opening words with a parrot and a bouquet cut out of his own sarees, standing in for painted illustrations
- [x] The khat: "8 + 6 = 1" set large, explaining the cotton and silk check
- [x] Collection as a lookbook: one saree per row, alternating sides, a close-up of the pallu laid over each photograph, Body / Border / Pallu swatches, "Enquire" on WhatsApp with the saree number typed
- [x] Close look: a magnifying glass over the weave
- [x] Concierge: a realistic phone playing a WhatsApp conversation
- [x] Visit: two of his sarees laid one over the other, with address, timings and WhatsApp
- [x] Footer with the bouquet motif, photo credits and an "Owner login" link to the dashboard
- [x] Works on phones and offline; respects "reduce motion"
- [ ] WhatsApp number, address, hours
- [ ] Photographs of his own weavers (the making uses credited Wikimedia Commons photos)
- [ ] All of his sarees (four so far), Instagram link
- [ ] Hosting and domain; tested on a real phone
- [ ] Security requirements (guide section 6)

## Photo credits

The six weaving photographs are from Wikimedia Commons under CC BY-SA or CC BY licences; the credits in the footer and on each photograph are a condition of using them. Replace them with his own weavers' photographs before launch if possible.

## Host it (Render)

New → Static Site → this repository, branch `main` → Build Command empty → Publish Directory `.`

While it is a demo the page carries `noindex`, so search engines leave it out. Remove that line from `index.html` when the client approves the site and it moves to his own domain.
