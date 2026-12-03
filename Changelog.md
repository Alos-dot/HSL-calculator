# Changelog

## 2026-12-02
- Added ticket zone selector: 2 zones (AB/BC/CD/DE), 3 zones (ABC/BCD/CDE),
  4 zones (ABCD/BCDE) and 5 zones (ABCDE)
- Updated default prices to current HSL adult fares (valid from 2 June 2026)
- Day ticket price now calculated as 1-day price × (days + 1) / 2, for 1–13 days
- Added 14-day and 30-day season tickets to the comparison (when a price is set)
- Prices are editable per zone and saved in the browser; added per-zone reset
- Price storage key changed to v2, so earlier saved prices are not carried over

## 2026-12-02 (first release)
- Converted the Google Sheets calculator to a standalone HTML/JavaScript page
- Compares single tickets, 10- and 20-ticket multi-journey tickets and day tickets
- Shows the cheapest option and the saving versus the second cheapest
- Editable ticket prices in the page; purchase history sheet excluded

## 2026-12-03
- Made the page end-user focused (removed developer instructions)
- Aligned the trips and days inputs on mobile
- Added Finnish/English language switcher
- Added README with instructions for updating default prices

## Known limitations
- Series ticket price is divided across the trips (no whole-series purchase mode)
- 2027 prices (effective 1 Jan 2027) not yet included
