# SALE — prototype spec

A modern shopping app, nothing more. The game is invisible: a flash-sale
countdown that **adding to cart extends**. Cart total is the score. Build as
`prototypes/sale.html` — one file, vanilla HTML/CSS/JS, no deps, works from
`file://`, mobile-first 390px (max-width 430px centered on desktop).

## The loop

1. App opens on a product grid. Banner at top: **⚡ FLASH SALE ENDS 0:30**.
2. Tap **ADD** on any product → it's in the cart, and the sale gets **+4s**
   (cap 0:59). A small green `+4s` floats off the timer so the rule teaches
   itself.
3. Timer hits 0:00 → checkout happens automatically → **order confirmed**
   screen: "Order placed 🎉 — 14 items · ₹38,400", item list, fake delivery
   date. That's the payoff. Button: "Shop the next sale" (replay).

No budget, no score UI, no game chrome. The tension is only "keep the sale
alive", the pleasure is shopping without hesitation.

## Numbers (tunable, put them in one config object at the top of the file)

- Start: 30s · per add: +4s · cap: 59s · timer turns red under 10s (color only,
  nothing pulses).
- Grid shows 8 products; an added product's slot backfills with a new one.
- Catalog: ~60 fabricated items, Indian-flavored, funny-but-plausible
  (sneakers, earbuds, ghee jar, beanbag, cursed gadgets). Each: name, price
  (₹199–₹14,999, `en-IN` formatting), MRP strikethrough + "% OFF" chip,
  emoji-as-image placeholder for v0.
- Never scraped, all made up.

## Look

Clean modern e-commerce — Myntra/Zara energy, NOT a game and NOT
receipt-core (that identity is parked with the roguelike). White background,
system font stack, one accent color for the sale banner/CTAs. Product card:
image area, name, price big, MRP struck, ADD button. Cart icon top-right with
a count badge. If a screen could pass for a real shopping app screenshot,
it's right.

## Feel (the craft layer — this is the moat)

- **Add to cart**: the one interaction that gets budget. Thumbnail flies to
  the cart icon (~300ms, ease-out), badge ticks up, timer bumps with the
  floating `+4s`. Snappy, interruptible, never blocks the next tap.
- Timer: tabular-nums so digits don't jiggle.
- Order-confirmed screen is the one-time celebration — items cascade in,
  total counts up. Up to ~800ms total, worth it.
- `prefers-reduced-motion`: everything collapses to instant/opacity-only.

## What this prototype must answer

1. Is "keep the sale alive by shopping" fun, or does it collapse into mashing
   ADD on anything? (If mashing: try diminishing returns — repeat-category
   adds give +2s — but only after seeing it fail.)
2. Does the confirmation screen land as a reward?
3. Does anyone replay without being asked?
