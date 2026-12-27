# KHANEX Equipment Private Limited

- **Business:** Commercial bakery & kitchen equipment (mixers, ovens, sheeters, dividers, slicers, proofers)
- **Status:** Product catalogue demo (hero search, 12 categories, 34 products, search + filters, product details, quote list sent on WhatsApp, about + company details, reviews, team contacts, FAQ, contact form + Google Map)
- **Phone / WhatsApp:** +91 88871 70711
- **Address:** Sakinaka, Andheri (East), Mumbai 400072 (confirm full street address)
- **Fonts:** Unbounded (headings) / Instrument Sans (body), Google Fonts
- **Colors ("Flame & Steel"):** steel navy #0f2233, flame orange #f26b1d, stainless grey #eef2f5, warm tint #fff4ec

## Colour styles (demo picker)

A bar at the top lets the client switch between 4 colour combinations; the whole site recolours instantly:

| Style | Main | Accent | Light tint |
|---|---|---|---|
| Flame & Steel (default) | #0f2233 | #f26b1d | #fff4ec |
| Ocean Teal | #0b2e33 | #0d9488 | #e6f6f4 |
| Charcoal & Red | #1b1b1d | #d62839 | #fdecee |
| Royal & Amber | #13245a | #d98306 | #fff5e3 |

Share a style directly: `index.html?theme=teal` (or `flame`, `charcoal`, `royal`).
After the client chooses: set that style's colours in the `@theme` block, then delete the `themeBar` section and the "COLOUR STYLES" script block.

## How it works

- All products live in one list at the top of the script (`CATS` and `PRODUCTS`). Add, remove or edit a machine there and the page, categories, counts, filters and footer update automatically.
- Search matches product name, category, size, fuel and use.
- "+ Quote" adds a machine to the quote list (saved in the visitor's browser). "Send quote request" opens WhatsApp with every machine listed.
- Phones get an app-style bottom bar: Home · Search · WhatsApp · Quote (with count) · Call. Desktop gets floating call + WhatsApp buttons.

## Confirm with the client before launch

- Product list and specs (typical values taken from common market models; no prices are shown, enquiries are by quote)
- Product photos (cards currently show category icons and "Photo coming soon")
- Email (currently TechFami demo email info@techfami.com)
- Full address, opening hours (Mon–Sat 10 AM – 7 PM placeholder)
- Service claims: installation & demo, warranty, pan-India delivery, spares
- Company details shown as "To be confirmed": year established, GSTIN, contact person name (also GSTIN in footer)
- Nature of business (shown as "Supplier & service provider") and payment modes (bank transfer, UPI, cheque)
- **Reviews are samples** (rating 4.7, 120 ratings, 3 reviews, response/quality/delivery %): replace with real Google reviews before launch, or remove the section
- FAQ answers (GST invoice, delivery, installation charges, warranty, payment, dealers)

Product range researched from two reference sites the client shared (products only, no design, text or prices copied).

## Deploy

Static site: `index.html` + `404.html`. Upload as-is to any host, or push to the client repo with `tools/push-client.sh khanex-equipment <repo-url>`.
# KHANEX-Equipment
