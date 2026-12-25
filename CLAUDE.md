# Gosan Poke & Roll — website (BRANDIT client)

New site for Gosan Poke & Roll, a family-owned poke and sushi restaurant at 2875 W Ray Rd #3, Chandler, AZ. Built by BRANDIT to replace their Wix site (gosanaz.com). The family reviews drafts in the BRANDIT client portal. Most visitors are on phones, so treat the phone layout as the main one.

## Stack and deploy

- Plain static site: one `index.html` with inline CSS and a few lines of JS. No framework, no build step.
- Hosted on Vercel, project `gosanaz` (Framework Preset "Other", build and output settings blank), at https://gosanaz.vercel.app until their domain moves over. Every push to `main` deploys to production. Repo: kaedenwellman/GosanAZ.
- Only external dependency: Google Fonts, **Bricolage Grotesque** (variable: opsz, wght 400–800), always at normal width. Fallback Helvetica Neue / Arial.

## Files

```
/index.html            the whole site
/img/                  photos (WebP, 700/1000 and 1400/1800 widths for srcset; the hero also has 2600) and the logo: logo-hero.png (orange with the fish and POKE & ROLL filled white, for the hero and link preview), logo.png (orange, see-through fish, used on white), logo-white.png
/og.jpg                1200x630 link preview; regenerate if the headline, hours or hero photo change
/favicon.png, /apple-touch-icon.png   the fish "O" from the logo
/application.pdf       their job application (from the old site)
/card/                 business card artwork: gosan-card-front.png and gosan-card-back.png (2100x1200, 3.5 x 2 in)
                       for BRANDIT's "Add a card you designed for them". card.html is the source: render each side
                       at 1050x600 with deviceScaleFactor 2. The QR opens https://www.gosanaz.com, so it keeps working
                       after the domain moves here.
```

## Content source

Everything comes from their old site and in-store menu boards (Dec 2026): hours, address, phone, email, ordering links, menu items and prices, catering sets, job application, photos. **Don't invent facts** (no made-up story, reviews, stats, minimums or lead times). The family chose to leave out a story section for now; add one only with details they send.

- Ordering links are copied exactly from their old site, tracking parameters included (the Grubhub link is Grubhub's restaurant link). Pickup: Clover. Delivery: DoorDash (order.online storefront), Uber Eats (order.store), Grubhub, Postmates.
- Reviews: only a "Read our reviews on Yelp" link (the `-chandler-5` Yelp page their old site's review button used). No star counts or quotes unless the family sends real ones.
- Hours are hard-coded (every day 10am–9pm) in the text, the JSON-LD and the "Open now" script (Arizona time, `America/Phoenix`). Change all three together.

## Design

- Colors (one hue family from the logo): logo orange `#F47844` (logo, headings on the black band; too light for text on white), deep orange `#C24419` (buttons with white text, links, prices), white background, ink `#241A14`, muted `#6B5A4E`, near-black `#18120E` for the Visit band and the photo scrims.
- Hero: the photo fills most of the first screen (`88svh`, `90svh` on desktop). The orange logo sits large and centred at the top with the three links centred under it; the headline, button, hours and delivery links are white, bottom left. Dark eased-gradient scrims at the top (plus a soft dark patch right behind the logo) and bottom (and from the left on desktop) keep the logo and white text readable; keep them if the photo changes.
- Follow BRANDIT's style rules: one big photo and one button in the hero, three nav links (Menu, Catering, Visit), short plain copy that doesn't sound AI-written, no label above the headline, no italics, no cream background, no condensed or squeezed letters, no dots between words, no arrows on buttons, nothing fading in, button text never wraps, focus rings kept, `svh` for tall things, shadows tinted warm, no thin weights on small text, no sideways scroll.
- Menu lines: name, dotted leader, price, in a grid so a long name wraps and the price stays right.

## Before launch (when the family approves)

- [ ] Remove `<meta name="robots" content="noindex">`.
- [ ] Change the absolute URLs in `og:image` and the JSON-LD `image` from the Vercel URL to `https://www.gosanaz.com`.
- [ ] Add `gosanaz.com` and `www.gosanaz.com` to the Vercel project and update DNS where the domain is registered (probably Wix). If they use email on the domain, keep the MX records. Cancel the Wix site plan only after the new site is live, and keep the domain itself renewed.

## Confirm with the family

- [ ] Prices are from the in-store boards. Are they current? (A sashimi promo image says $12.95; the board says 12.99.)
- [ ] Chef's choice sashimi (10 pcs with ponzu) was on the old homepage without a price. Still offered, and at what price?
- [ ] Mandu on its own (old promo image, no price)?
- [ ] Catering: priced per set as shown. Any minimum order or notice needed?
- [ ] Holiday hours, and whether they're still hiring.
- [ ] Higher-resolution or newer photos, and a photo of the storefront or the family if they'd like one.
