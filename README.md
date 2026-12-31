# KHANEX Equipment Private Limited

- **Business:** Commercial bakery & kitchen equipment (mixers, ovens, sheeters, dividers, slicers, proofers)
- **Status:** Product catalogue demo (hero search, 13 categories, 100 products (all with photos), search + filters, product details, quote list sent on WhatsApp, about + company details, reviews, team contacts, FAQ, contact form + Google Map)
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

- Product list and specs: now taken from the client's sheet `MACHINE DETAILS-2025.xlsx` (see below). The 7 older placeholder machines that were not in the sheet were removed (and the empty Rusk category with them). No prices are shown, enquiries are by quote.
- Email (currently TechFami demo email info@techfami.com)
- Full address, opening hours (Mon–Sat 10 AM – 7 PM placeholder)
- Service claims: installation & demo, warranty, pan-India delivery, spares
- Company details shown as "To be confirmed": year established, GSTIN, contact person name (also GSTIN in footer)
- Nature of business (shown as "Supplier & service provider") and payment modes (bank transfer, UPI, cheque)
- **Reviews are samples** (rating 4.7, 120 ratings, 3 reviews, response/quality/delivery %): replace with real Google reviews before launch, or remove the section
- FAQ answers (GST invoice, delivery, installation charges, warranty, payment, dealers)

Product range first researched from two reference sites the client shared (products only, no design, text or prices copied).

## Products from the client sheet (MACHINE DETAILS-2025.xlsx)

Names, specs and photos below come from KHANEX's own machine sheet ("Imported" + "Indian" tabs). Photo credits: images supplied by KHANEX inside that sheet (manufacturer catalogue pictures). All other brand and dealer marks are painted out of the photos so only KHANEX shows: the "Hongling" logos and badges (on the backgrounds and on the ovens/mixers), "ALZAIN" badges and nameplates (rotary and convection ovens, mixers, slicer, real photos, cartons in the background), an "Aggarwal Distributors" mark, and a sales caption on the 6.2 L mixer photo. The supplier brand name is also removed from product names and specs. Untouched originals are not kept in the repo; 5 pictures were EMF files and were converted to JPG. File names in `images/` say which machines use them (one picture is shared by sister models, e.g. `spiral-mixer-twin-timer.jpg`).

- **Planetary mixers (16):** Stand mixer 7 L and 6.2 L, 10 L, 20 L (belt, gear, N201 Premium), 30 L (belt, gear), 40 L (+ three phase), 45 L Indian make, 60 L (auto lifter, heavy duty, Indian make), 80 L, 140 L
- **Spiral mixers (23):** 10, 20 (BS-20H), 21, 30 (BS-30H, twin timer), 35, 40 (+ BS-40H, twin timer), 50, 60 (+ BS-60H, twin timer), 80 (+ heavy duty), 130 L; N-50T, N-80T, N-120T; Indian make 25, 35, 60, 100 kg
- **Electric deck ovens (7):** 1D 1T, 1D 2T, 1D 2T + 10-tray proofer, 1D 3T, 2D 4T, 2D 6T, 3D 6T
- **Gas deck ovens (9):** 1D 1T, 1D 2T (+ digital), 1D 3T, 2D 4T (+ digital), 2D 6T, 3D 6T, 3D 9T
- **Rotary & convection ovens (15):** rotary 12 T gas, 12 T diesel, 18, 24, 36, 44, 84 tray; convection 4 T steam, 5 T electric, 5 T gas (+ digital), 6 T electric, 8 T gas, 10 T gas (+ digital)
- **Dough sheeters (5):** 520 mm table top, 520 mm floor, 630 mm (own 4-photo gallery), JDR-520, JDR-650
- **Dividers, rounders & moulders (3):** semi-automatic and automatic divider rounder, bread/toast moulder
- **Bread slicers (6):** 10 mm (37 blades), 12 mm, 15 mm (25 blades), table top, stand model, double frame
- **Proofers (2):** 6 tray (XF-6D), 16 tray
- **Cake & cream (1):** cake cream machine
- **Pizza (3):** pizza oven 1 tier and 2 tier, pizza dough roller 15 inch
- **Café & snacks (9):** waffle cone maker, waffle baker, sandwich griller, electric fryer 6 L and 6+6 L, gas fryer 6 L, food display warmer, softy machine, meat mincer 12 No.
- **Packaging (1):** pouch packing machine BR PPL 404 D

**Real KHANEX photos** (10 WhatsApp zips sent 31 Dec 2026, files `images/real-*.jpg`, cropped to 3:4) are added as extra gallery photos after the white-background catalogue picture: Planetary Mixer 20 L, 40 L, 60 L Heavy Duty; Spiral Mixer 40 L; orange-head spiral (on BS-20H/30H and BS-40H/60H); Gas Deck Oven 1 Deck 2 Tray and 2 Deck 4 Tray Digital; Convection Oven 4 Tray. The photos did not say which size each machine is, so these matches are by look: confirm with KHANEX.

**Product details panel:** compact, no scrolling (checked for all 100 products at 375×812 and 375×667): shorter photo, specs as a 2-column list, one-line trust row, related models only on desktop. On desktop, hovering the photo shows a zoom lens and a magnified view over the text side (Amazon style); the text comes back when the mouse leaves. Phones keep swipe and tap.

Sheet points to confirm: 30 L gear mixer lists a 25 L bowl; 80 L spiral (twin timer) lists a 70 L bowl; "Spiral Mixer 25 kg" lists 35 kg flour (same as 35 kg model); "Indian" tab "Spiral Mixer 30Kg" has the same specs as the 35 kg model (not added twice) and row 6 of that tab has no name (not added); the 3 Deck 6 Tray electric oven mentions a gas burner (left out); rotary 36 / 44 tray mention wood fuel.

## Photos and loading speed

`images/*.jpg` are the originals. The page loads WebP copies made from them: `images/thumb/` (max 480 px, about 9 KB each) for product cards, the category menu, the floating hero photos and gallery buttons, and `images/web/` (max 1200 px) for the slider, details view and zoom. The icon library loads in the background, so product cards appear without waiting for it.

When you add or replace a photo, make both copies (macOS, `brew install webp`):

```bash
cd images && f=new-photo.jpg; b=${f%.jpg}; cwebp -q 72 -resize 480 0 "$f" -o "thumb/$b.webp"; cwebp -q 80 -resize 1200 0 "$f" -o "web/$b.webp"
```
(use `-resize 0 480` / `-resize 0 1200` for tall photos, and never enlarge a small photo). Then add it to `PHOTOS` as `pic('new-photo.jpg')`.

## Deploy

Static site: `index.html` + `404.html`. Upload as-is to any host, or push to the client repo with `tools/push-client.sh khanex-equipment <repo-url>`.
# KHANEX-Equipment
