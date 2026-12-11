# Launch checklist

Everything Rich needs to do or decide before the site goes live. Tick as you go.

## Decisions (Rich to update)
- [x] **Brand name.** Mendip Drainage (chosen 25 Nov 2026, base moved from Yeovil to Wells; replaced Yeo Drainage).
- [ ] Check "Mendip Drainage" on Companies House and the IPO trade mark search before registering the company.
- [x] **Domain.** mendipdrainage.com bought on Cloudflare (25 Nov 2026).
- [ ] Optional: buy mendipdrainage.co.uk if free and redirect it to the .com.
- [ ] **Prices.** Confirm or change every figure in `src/config.js` → `prices` against real supplier quotes and labour costs. Confirm they include VAT.
- [ ] **Claims on the site to confirm are true:** "usually 3 to 5 working days on site", "Part P registered electrician" for the power supply, "we prepare and submit the building control application" and the opening hours.
- [x] **Guarantee and insurance details:** not shown on the site, by Rich's choice (4 Dec 2026).

## Business setup
- [ ] Company registration; add name and number to `src/config.js`.
- [x] Phone number: 07817 976703 (Rich's mobile), added 11 Dec 2026. Shown in the header, footer, mobile call bar, contact and thank-you pages and schema. The main buttons still go to the contact form.
- [x] Business email on the new domain: hello@mendipdrainage.com (and any other address) forwards to Gmail via Cloudflare Email Routing. Receive only.
- [x] Reply as hello@: Gmail "Send mail as" through SMTP2GO, domain verified with DKIM (26 Nov 2026). Free plan: 1,000 emails a month, 200 a day, 5 sender domains; lower limit while the domain is under 3 months old.
- [ ] Public liability insurance (and employer's liability if hiring).
- [ ] Waste carrier registration with the Environment Agency, if you will carry any waste yourself. Otherwise use a registered tanker firm.
- [ ] British Water accreditation: optional. Their service engineer course is mainly for servicing, which we do not offer; check whether an installer route exists.
- [ ] Manufacturer approved installer status (Klargester, Marsh, Tricel, Graf, WPL).
- [ ] Trade accounts with local merchants (see `research/suppliers-and-costs.md`).
- [ ] Call Somerset Council and Dorset Council building control: fee for a treatment plant replacement, and how they like applications submitted.
- [ ] ICO data protection fee registration; update the privacy page.

## Website
- [x] Contact form: Web3Forms (free, 250 enquiries a month), set up 26 Nov 2026; account moved to hello@mendipdrainage.com on 2 Dec 2026 (new key in `src/config.js`). Enquiries go to hello@, which forwards to Gmail. After sending, visitors land on /thank-you/.
- [x] Competitor research for the Wells area added to `research/competitors.md` (4 Dec 2026). Our home page was result 1 for "septic tank replacement wells somerset".
- [x] Phosphate catchment checked for all 30 towns against Natural England's nutrient neutrality data (4 Dec 2026). Cheddar, Burnham and Weston are outside; Wedmore and Bridgwater towns are outside with some nearby villages inside. Bridgwater was wrongly marked as inside, now fixed.
- [x] Road miles for every town checked with OpenStreetMap routing and fixed in `src/data/areas.js` (4 Dec 2026). 22 of 29 changed, mostly by 1 or 2 miles; Taunton was 32, now 28.
- [ ] About page: add the real founder story and team photo (no invented history).
- [ ] Have a designer refine the Mendip logo mark before printing vans and signs.
- [ ] Replace or add to the SVG illustrations with real job photos once jobs are done.
- [ ] Real photos of jobs (with customer permission, no house numbers).
- [ ] `node build.js` shows no placeholder warnings, and `node scripts/check.js` shows 0 errors.

## Go live
- [x] Cloudflare Pages project "mendipdrainage" connected to GitHub NoMhawk/mendipdrainage, output folder `site` (26 Nov 2026). Redeploys on every push to main.
- [x] mendipdrainage.com and www attached to the mendipdrainage Pages project (25 Nov 2026).
- [x] HTTPS forced, mendipdrainage.com redirects to https://www.mendipdrainage.com (matches `url`).
- [x] Cloudflare Web Analytics on for mendipdrainage.com (automatic setup, no script in the code). Old yeodrainage.pages.dev entry deleted (26 Nov 2026).
- [x] Google Search Console: domain verified by DNS, sitemap submitted (25 Nov 2026). Sitemap shows Success with 63 pages, and the home page is indexed (checked 26 Nov 2026).
- [ ] Bing Webmaster Tools: import from Search Console.
- [x] Cloudflare Email Address Obfuscation turned off (26 Nov 2026), so hello@ shows as a plain link Google can read.
- [x] DMARC record added through Cloudflare DMARC Management (26 Nov 2026): `v=DMARC1; p=none`, reports shown in Cloudflare > Email > DMARC Management. After a few weeks of clean reports, consider tightening to `p=quarantine`.

## Local SEO (the biggest win for a local trade)
- [ ] **Google Business Profile**: category "Septic system service" (plus "Drainage service"), service area set to the towns in `research/service-area.md`, not a shop address if run from home. Add services, photos, opening hours, website link.
- [ ] Ask every customer for a Google review (a printed card in the handover pack).
- [ ] Citations: Checkatrade, TrustATrader, Yell, Thomson Local, Bing Places, Apple Business Connect, British Water register. Name, address and phone must be identical everywhere.
- [ ] Introduce yourself to estate agents and conveyancers in Wells, Glastonbury, Street, Shepton Mallet and Cheddar (selling-a-house is the main lead source).
- [ ] Run the keyword map head terms through Google Keyword Planner and add volumes to `seo/keyword-map.md`.
