# HSL-calculator
A calculator for HSL ticket prices. Accessible through https://alos-dot.github.io/HSL-calculator/

A single-page calculator that shows the cheapest HSL (Helsinki region public transport) ticket for a given number of trips and days. It works on desktop and mobile, in Finnish and English, and needs no server or build step.

## What it compares

- Single tickets
- 10- and 20-journey tickets
- Day tickets (1–13 days)
- 14- and 30-day season tickets (only when a price is set)

Zones: 2 (AB, BC, CD, DE), 3 (ABC, BCD, CDE), 4 (ABCD, BCDE) and 5 (ABCDE). Prices are adult fares for the HSL app and HSL card.

## Run locally

Open `index.html` in a browser.

## Publish with GitHub Pages

1. Upload `index.html` to the root of the repository.
2. Go to **Settings → Pages**, select **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. The site appears at `https://<username>.github.io/<repository>/`.

## Updating the default prices

All default prices are in the `DEFAULTS` block at the start of the `<script>` section in `index.html`:

```js
const DEFAULTS = {
  "2": { single: 3.30, s10: 29.70, s20: 56.10, day1: 10.60, season14: 0, season30: 73.90 },
  ...
};
```

Each key is the number of zones (`"2"`–`"5"`). Fields:

| Field | Meaning |
|-------|---------|
| `single` | Single ticket price |
| `s10`, `s20` | Total price of a 10- or 20-journey ticket |
| `day1` | Price of a 1-day ticket |
| `season14`, `season30` | Price of a 14- or 30-day season ticket (`0` = not compared) |

Notes:

- Day ticket prices for 2–13 days are calculated as `day1 × (days + 1) / 2`, which matches HSL's day ticket price list. Only `day1` needs updating.
- Users can edit prices on the page. Edited prices are stored in the user's browser and override the defaults. After changing `DEFAULTS`, increase the version in `PRICES_KEY` (for example `"hsl-laskuri-v2"` → `"hsl-laskuri-v3"`) so that everyone gets the new defaults.
- Also update the price list date and the fare change text in the `footer` strings (Finnish and English) in the `TEXT` block.
- Verify prices at [hsl.fi](https://www.hsl.fi/en/tickets-and-fares).

## Disclaimer

This is an unofficial tool and is not affiliated with HSL. Prices may change. Check current prices at hsl.fi before buying tickets.
