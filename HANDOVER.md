# mendipdrainage.com: handover

Written 11 Dec 2026 from the old Claude Code chat "MendipDrainage.com" (25 to 30 Nov), two project threads (4 Dec and 11 Dec) and the git history of NoMhawk/mendipdrainage (22 commits, 24 Nov to 11 Dec). CLAUDE.md, AGENTS.md, brand/ and research/ hold the detail; this file is the short version. Stale notes found while writing it (seo-checklist phone rule, Web3Forms account, brand-context email, CLAUDE.md title) were fixed in the same commit.

## What it is
A static lead-generation site for a Wells-based septic tank replacement business (install and replace treatment plants; no servicing). Not trading yet: no company, no insurance, no jobs, no reviews. Built to win local search across the Mendips, Somerset, Bath, north Dorset and west Wiltshire.

## Current state (11 Dec 2026)
- Live at https://www.mendipdrainage.com on Cloudflare Pages, auto-deployed from `main` of GitHub NoMhawk/mendipdrainage (public). Push to main = live in about a minute.
- About 63 pages: services, guides, ~30 town pages, selling-a-house page, septic tank checker, prices, contact, thank-you.
- Contact: Web3Forms form, hello@mendipdrainage.com, and Rich's mobile (added 11 Dec). Main buttons still go to the form.
- Search Console (3 months to ~9 Dec): ~490 queries, ~4 clicks, average position about 72. Visibility is there; rankings are not. Only "phosphate credits" queries sit near page 2 (positions 17 to 30). Head terms like "septic tank replacement" are at position ~88.

## Decisions made (and when)
- 24 Nov: started as "soakaway", then "Yeo Drainage" (Yeovil base).
- 25 Nov: rebranded to Mendip Drainage, base moved to Wells. Domain bought on Cloudflare. Treatment plant servicing dropped: install and replace only.
- 26 Nov: deploy from GitHub (manual zip upload dropped). Repo moved from NoMhawk/soakaway. Email obfuscation off, DMARC p=none.
- 28 Nov: selling-a-house page rebuilt (seller's checklist, TA6 form, replacement choices). Rich said "not now" to a printed leaflet.
- 30 Nov: all phone numbers removed, contact form only (Rich's choice).
- 2 Dec: form enquiries go to hello@mendipdrainage.com (new Web3Forms key).
- 4 Dec: home page targets Mendip/Somerset, Wells left to the Wells page. Form takes phone or email. Checker answers prefill the form. Phosphate catchments and road miles checked for every town. No insurance or guarantee details on the site (Rich's choice).
- 11 Dec: phone number put back (07817 976703, Rich's mobile), reversing 30 Nov. Logo squash and cut-off quote button fixed.

## Open tasks
Mostly Rich's, from `launch-checklist.md`:
- Business: Companies House and trade mark check, register the company, public liability insurance, waste carrier registration if needed, ICO fee, manufacturer approved-installer status, trade accounts, building control fees (Somerset and Dorset councils).
- Content: confirm every price in `src/config.js` (inc. VAT?), confirm the claims "3 to 5 working days on site", "Part P electrician", "we submit building control", opening hours. Real founder story for About. Real job photos. Designer to refine the logo.
- Local SEO: Google Business Profile (the biggest missing piece), Bing Webmaster import, citations, reviews, estate agent and conveyancer intros, Keyword Planner volumes into `seo/keyword-map.md`.
- Optional: buy mendipdrainage.co.uk.
- Do not re-edit pages changed in the last 6 weeks without checking `/mnt/project-files/search-console/edit-log.md` (site-wide phone change logged 11 Dec).

## Gotchas
- Phone flip-flop: removed 30 Nov, re-added 11 Dec. Current truth is `src/config.js`. If you find an old note saying "no phone", it is out of date.
- The old chat said it saved the no-phone rule to its own local memory. That memory lives on Rich's PC, not in the repo, so new project threads won't see it (good, since it's out of date).
- `site/` is committed build output. Never edit it by hand: change `src/` or `static/`, run `node build.js` then `node scripts/check.js` (0 errors) before pushing.
- Every legal or technical claim must match `research/regulations.md`. England only.
- The repo is public: never commit secrets. The Web3Forms key in config is public by design.
- Don't delete the Search Console TXT record or the SMTP2GO CNAMEs in Cloudflare DNS.
- The Claude preview pane couldn't open the local server in the old chat; headless Chrome screenshots worked instead.

## Where credentials live (no secrets here)
- Cloudflare (domain, DNS, Pages, Email Routing, Web Analytics, DMARC): Rich's Cloudflare account.
- GitHub: NoMhawk.
- Web3Forms: account hello@mendipdrainage.com (since 2 Dec).
- SMTP2GO: account smtp2go@richietaylor.net, SMTP user `mendipdrainage`, mail-eu.smtp2go.com:587. Password is in Gmail's "Send mail as" settings / SMTP2GO, not in the repo.
- Google Search Console: domain property mendipdrainage.com, Rich's Google account. API token script: `/mnt/project-files/gsc-setup/get-gsc-token.ps1`.
