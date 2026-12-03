# Monmouth Rugby Football Club: redesign proposal

[![Monmouth RFC social preview: plum, white and sky-blue kit hoops sweep across the frame, then a navy field closes in around the MONMOUTH wordmark and the Rugby Football Club lockup lands](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **monmouthrugbyclub.com**, the site of Monmouth Rugby Football Club (founded 1973 at Brookdale Community College; men's side and the Monmouth Renegades women's side in EPRU Division 2; home pitch Thompson Park, Lincroft; clubhouse The Wilde Rover, Red Bank). Replaces the current WordPress + WooCommerce block theme (Bluehost "WonderBlocks" starter).

## Concept

**Every Monmouth story ends at the Rover.** The page follows a real Saturday: the club photo up front, then the two sides, then match day at Thompson Park (Renegades ~11:00, men ~1:00), then the walk to the club-owned clubhouse in Red Bank. History is told as an **honors wall** of bricks, and the set piece is the clubhouse's real fundraiser: **Lay your brick.** Pick Standard 4″×8″ or Double 8″×8″, type an engraving, and watch the Walk of Honor lay itself in front of The Wilde Rover at night while your brick lifts above its glowing slot and the letters stamp in. It sells the actual $100–$150 product instead of burying it in a "Store" menu.

**Page order:** photo hero → at-a-glance band → teams (Men's / Renegades tabs, Fall 2026 fixtures as real tables) → match day → The Wilde Rover → honors wall → Walk of Honor engraver + T-shirt → join in 3 steps → FAQ → footer.

**Carried over from the live brand:** the crest (hotlinked from the club's media library, set in a woven-patch roundel), kit navy `#18204F` and plum `#7A1E43` sampled from the club's own Fall 2026 schedule graphics, crest sky blue `#8DBDE6`, the condensed-caps + flourish pairing those graphics use, the club's own photos, and its own phrases ("More than a club," "Character, Competition, and Community," "New friends are always welcome").

## Audit summary (live site, December 2026)

1. **Template demo pages are live and in the sitemap.** Yoast's `page-sitemap.xml` submits `/home-version-1/`, `/home-version-2/`, `/about/`, `/contact/`, `/community/` and `/member-login/`. `/home-version-1/` shows **fake testimonials** ("John Doe," "Jane Smith," "Emily Davis") with "Average Rating: 4.8 out of 5 based on 150 reviews," a placeholder `info@mrfc.com` address and "Powered by WordPress Hosting" (Bluehost); `/contact/` is a stock **"ABC Apparel" product spec** (100% Cotton, Blue, 1.2 lbs) with an Unsplash photo, and that text is its `og:description`. Google can index and quote all of it. → Delete or `noindex` them and drop them from the sitemap.
2. **There's no way to contact the club.** No email, phone or contact form anywhere real; the "Contact" page is the template above. → A real contact route (role email or form) in the footer and FAQ.
3. **Women's page describes the men's team.** `/womens-rugby/` reads "The Monmouth RFC **Men's** team competes…" (its meta description too), never names the Renegades, and both team pages publish an editor's note: "Thompson Park, in Lincroft, NJ. **(link to directions?)**". Men's History has a heading "Modern Era (2010s-Present) **TO BE REWRITTEN**"; Women's History is "under development." → Rewritten team copy; Renegades named everywhere.
4. **Schedules are images only.** The Calendar page is two PNG graphics: unreadable to screen readers and search, no add-to-calendar, and the Renegades' Oct 24 match has no opponent. Fall is over with nothing about spring. → HTML fixture tables (built here), with a spring placeholder.
5. **Dead links site-wide.** Footer Twitter, Facebook, LinkedIn, YouTube, Privacy Policy and Terms all go to `#`; the club has no Twitter/LinkedIn/YouTube listed anywhere. The team pages' "Facebook" link is a Facebook **search** URL. The real Instagram accounts appear only on team pages. → Only real links (both Instagrams, newsletter).
6. **Stale notices.** The ticker still says "Watch this space for Holiday party info" and "Next Season Starts Today"; the May 9, 2026 Monmouth Day info sheet (ticket links, pricing) is still published.
7. **SEO basics.** Every page's H1 is the site name in the header (same H1 site-wide); no meta descriptions anywhere, so `og:description` is truncated body copy; titles have no location ("Home - Monmouth Rugby Football Club"); no structured data; the Shop page has no description or image.
8. **Media served from a staging copy.** Homepage and Rover images load from `/staging/3016/wp-content/…` while `og:image` uses the live path; the staging install is publicly reachable. Hero photo has empty alt text. → Move media to the live library; describe each photo.
9. **Accessibility.** axe on the live homepage: **6 rule types / 9 nodes** (cyan `#3CE9EC` on purple `#A55BAE` ticker text fails contrast at ~2.9:1, a focusable item inside `aria-hidden`, duplicate/nested footer landmarks, content outside landmarks). The account link's text is the raw URL "https://monmouthrugbyclub.com/my-account/". This build: **0 violations** at 1440, 390 and 360px.
10. **Small stuff:** brick product says "Double (8″8″)" (missing ×); Store needs three clicks to see a price; the "Join Our Club" button leaves the site for a Google Form with no context; WooCommerce cart drawer markup on every page.

Security note kept out of writing to the club: the public staging path (item 8).

## What's in the redesign

- **Hero:** the Monmouth Day club photo full-bleed, "More than *a* club." rising line by line, the club's own lede, Join / Come to a match, and "What brings you here?" chips (play / watch / pint at the Rover) that jump to the right section (the play chip also opens the Men's tab).
- **At-a-glance band** (plum, pitch-stripe texture): 1973 · 2 sides · 1996 · Tue & Thu. "Years ago" is computed from today's date.
- **Teams:** `role=tablist` with arrow/Home/End keys, `hidden` panels, tallest panel height reserved so nothing below moves. Each side: real copy (Renegades rewritten from facts on the site), league/seasons/practice/kickoff facts with map links, Fall 2026 fixtures as accessible tables (scrollable region is focusable and labeled), Join + Instagram.
- **Match day:** a Saturday timeline (11:00 Renegades → 1:00 men → the Rover) whose line draws in on scroll; Thompson Park and Loffredo Fields cards with directions.
- **The Wilde Rover:** since-1996 story, address, directions, a photo mosaic (sign, bar, trophy room, both buildings) and the Red Bank Green virtual tour.
- **Honors wall:** 11 bricks from 1973 to today, color-coded milestones / championships / seasons, laid course by course on scroll.
- **Walk of Honor (set piece):** size toggle (`aria-pressed`), live engraving inputs (3 lines Standard, 4 Double), a night scene of the Rover with the brick path in perspective; on first view the path lays itself row by row and the engraving types in. `aria-live` readout; `role=img` stage. Double bricks take two courses with half-bricks either side. Plus the Wilde Rover T-shirt.
- **Join in 3 steps** (form → Tue/Thu practice → newsletter), 7-question FAQ (matches the FAQPage JSON-LD), footer with places and real links only.
- **Mobile tab bar** (≤980px): crest · Teams · Match day · Rover · **Join** pill. Rises after load, visible from hero to footer, scroll-spy marks Teams / Match day / Rover, nothing at the hero; hidden on desktop.

## Spacing, type & performance

- Tokens 8/12/16/24/32/48/64px; section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--track-label:.12em`.
- Fonts: **Big Shoulders** 800/900 (display, echoing the club's schedule graphics), **Instrument Sans** 400–700 (body), **Zilla Slab** 600/700 + 600 italic (accents and brick engraving: low-contrast slab, holds up at small sizes and on dark).
- One `backdrop-filter` (sticky header), one rAF scroll handler with `getBoundingClientRect()` (reveals, set-piece beat, scroll-spy), no blend modes, lazy-loaded `srcset` images via the club's Jetpack CDN.
- Load sequence: header slides in → headline lines rise from padded masks → lede/CTAs fade up → chips spring in → tab bar rises last. Gated on `load` + `fonts.ready` + 250ms (4s fallback). Reduced motion shows final states; without JS everything is visible.
- Phones: hero chips, match-day stops, Rover photos and join steps become snap-scrolling swipe rows; the Walk of Honor stage moves above the form; team text comes before the fixtures.
- Verified at 1440/390/360: no horizontal overflow, no console errors, axe 0 violations, no targets under 24px, tab bar visible at every scroll position with and without reduced motion, one scroll-spy item per mapped section, tabs/menu keyboard behavior OK.

## Pass: Dec 3 — brand-led social preview

- Replaced the first OG cut (illustrated Rover facade, floating brick, mock tab bar), which replayed the hero set piece, with a type-and-kit piece: hoops slide in from alternating sides, a navy field irises in around a knocked-out MONMOUTH wordmark fitted to 1056px, the hoops keep crawling slowly inside the letters, and the lockup and collar stripe land. Navy hoops were dropped from the fabric so the letterforms stay solid against the navy field. Frame-to-frame motion checked for even steps. OG/Twitter alt text and the VideoObject description updated.

## Notes before launch

- **Photos and crest are hotlinked** from the club's WordPress media library (`i0.wp.com`). Move them to the new host at launch and confirm the club holds the rights (bar photo shows members).
- **Social preview** is deliberately brand-led rather than a replay of the hero: the kit hoops (plum with white and sky pinstripes) sweep in, a navy field irises down to the MONMOUTH wordmark cut out of them, and the Rugby Football Club / Est. 1973 / "More than a club." lockup lands over a kit-collar stripe. No illustration or UI. The crest isn't in it yet (the sandbox couldn't download club media); add it to the lockup once the master file is in hand.
- **Icons** (`favicon.svg`, `logo.svg`, PNG icons) are a simplified quartered shield from the crest's colors. Replace with marks cut from the club's master crest vector.
- **No invented claims.** Every fact is from the live site. Confirm: Renegades seasons (the women's page copy duplicated the men's, so "Spring & Fall" and Tue/Thu practice are assumed shared); the Renegades' Oct 24 opponent; brick pricing by size ($100 vs $150 is implied by the range, not stated); engraving line counts (set to 3/4 for the demo; the vendor sets the real limits).
- Join and newsletter links go to the club's existing Google Form and Mailchimp page.

## Files

`index.html` · `logo.svg` · `favicon.svg` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` · `site.webmanifest` · `og/og-video.mp4` · `og/og-image.jpg` · `og/og-preview.gif` · `og/og-video.html`

## Social preview & metadata

Live: https://monmouth-rugby-club.vercel.app

`og:url` and the canonical point at the deploy URL until launch, so Facebook and LinkedIn show this preview instead of re-scraping the old site. **At launch, find-and-replace the deploy URL with the real domain** in `index.html`, then run it through the Facebook Sharing Debugger.
