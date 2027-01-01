# First Serve Pickleball

A small static directory of beginner-friendly pickleball open play and first-gear advice, for players anywhere in the United States. Owned by Jay Oku. Orange County, CA was the first live city page, followed by Los Angeles, CA, San Diego, CA, Phoenix, AZ, Las Vegas, NV, Portland, OR, Seattle, WA, Salt Lake City, UT, Denver, CO, Austin, TX, Dallas, TX, Houston, TX, San Antonio, TX, Chicago, IL, Atlanta, GA, Nashville, TN, Charlotte, NC, Tampa, FL, Orlando, FL, Miami, FL, Naples, FL, New York City, NY, Boston, MA, Philadelphia, PA, and Washington, DC, then Minneapolis, MN, Columbus, OH, Raleigh, NC, Indianapolis, IN, Albuquerque, NM, Boise, ID, and Milwaukee, WI.

The public site name is set in one place: `src/config.json` (`site_name`). Change it there and rebuild.

## Quick start

```bash
python3 build.py
python3 -m http.server 8080 --directory dist
```

Then open http://127.0.0.1:8080/

The published site is https://firstservepickleball.us at the host root, so `base_path` is empty and that local URL matches production paths. If `base_path` is set, serve the built files under that subpath. There are no runtime dependencies. The builder is a single Python 3 script.

## What gets built

Source lives in `src/`. The build writes HTML, CSS, `sitemap.xml`, and `robots.txt` into `dist/`.

| Source | Output |
| --- | --- |
| `src/pages/home.md` | `dist/index.html` |
| `src/pages/about.md` | `dist/about/index.html` |
| `src/pages/privacy.md` | `dist/privacy/index.html` |
| `src/pages/coaches.md` | `dist/coaches/index.html` |
| `src/pages/featured-listings.md` | `dist/featured-listings/index.html` |
| `src/pages/find-open-play.md` | `dist/guides/find-open-play/index.html` |
| `src/pages/first-paddle.md` | `dist/guides/first-paddle/index.html` |
| `src/pages/what-to-bring.md` | `dist/guides/what-to-bring/index.html` |
| `src/pages/lessons-and-clinics.md` | `dist/guides/lessons-and-clinics/index.html` |
| `src/pages/indoor-drop-in.md` | `dist/guides/indoor-drop-in/index.html` |
| `src/pages/parks-reservation-page.md` | `dist/guides/parks-reservation-page/index.html` |
| `src/pages/ratings-and-skill-levels.md` | `dist/guides/ratings-and-skill-levels/index.html` |
| `src/pages/etiquette.md` | `dist/guides/etiquette/index.html` |
| `src/pages/kitchen-rule.md` | `dist/guides/kitchen-rule/index.html` |
| `src/pages/scoring.md` | `dist/guides/scoring/index.html` |
| `src/pages/serving-rules.md` | `dist/guides/serving-rules/index.html` |
| `src/pages/line-calls.md` | `dist/guides/line-calls/index.html` |
| `src/pages/doubles-positioning.md` | `dist/guides/doubles-positioning/index.html` |
| `src/pages/third-shot-drop.md` | `dist/guides/third-shot-drop/index.html` |
| `src/pages/dinking.md` | `dist/guides/dinking/index.html` |
| `src/pages/practice-drills.md` | `dist/guides/practice-drills/index.html` |
| `src/pages/indoor-vs-outdoor-balls.md` | `dist/guides/indoor-vs-outdoor-balls/index.html` |
| `src/pages/stacking.md` | `dist/guides/stacking/index.html` |
| `src/pages/return-of-serve.md` | `dist/guides/return-of-serve/index.html` |
| `src/pages/court-dimensions.md` | `dist/guides/court-dimensions/index.html` |
| `src/pages/faults.md` | `dist/guides/faults/index.html` |
| `src/pages/singles.md` | `dist/guides/singles/index.html` |
| `src/pages/wrong-server-receiver-position.md` | `dist/guides/wrong-server-receiver-position/index.html` |
| `src/pages/timeouts-and-injuries.md` | `dist/guides/timeouts-and-injuries/index.html` |
| `src/pages/paddle-grip.md` | `dist/guides/paddle-grip/index.html` |
| `src/pages/pickleball-terms.md` | `dist/guides/pickleball-terms/index.html` |
| `src/pages/pickleball-for-tennis-players.md` | `dist/guides/pickleball-for-tennis-players/index.html` |
| `src/pages/pickleball-shoes.md` | `dist/guides/pickleball-shoes/index.html` |
| `src/pages/warm-up.md` | `dist/guides/warm-up/index.html` |
| `src/pages/first-tournament.md` | `dist/guides/first-tournament/index.html` |
| `src/pages/how-to-play.md` | `dist/guides/how-to-play/index.html` |
| `src/pages/leagues-and-ladders.md` | `dist/guides/leagues-and-ladders/index.html` |
| `src/pages/playing-in-the-wind.md` | `dist/guides/playing-in-the-wind/index.html` |
| `src/pages/volleys.md` | `dist/guides/volleys/index.html` |
| `src/pages/beginner-mistakes.md` | `dist/guides/beginner-mistakes/index.html` |
| `src/pages/erne-and-atp.md` | `dist/guides/erne-and-atp/index.html` |
| `src/pages/choosing-a-doubles-partner.md` | `dist/guides/choosing-a-doubles-partner/index.html` |
| `src/rollout.json` | national cities hub at `dist/cities/index.html` |
| `src/cities/*.json` | `dist/cities/<slug>/index.html` |
| `src/partials/aikai.html` | inserted wherever `{{FEATURE:aikai}}` appears, if `features.aikai` is true |
| `src/partials/signup-checklist.html` | appended to guide pages and city pages |
| `src/static/` | copied into `dist/`, including `styles.css` and `checklist/first-serve-beginner-checklist.pdf` |

## Planned pages

Ship remaining national guides first, then interleave new city pages from the rollout list. Live pages are marked.

National guides:

- How to find beginner-friendly open play (live), including how to find a city or county parks page
- First paddle guide (live)
- What to bring (live)
- Lessons and clinics (live)
- Indoor drop-in (live)
- Reading a parks reservation page (live)
- Ratings and skill levels explained (live)
- Etiquette (live)
- The kitchen rule explained (live)
- Pickleball scoring explained (live)
- Pickleball serving rules explained (live)
- Pickleball line calls explained (live)
- Pickleball doubles positioning for beginners (live)
- The third shot drop explained for beginners (live)
- Dinking explained for beginners (live)
- Pickleball practice drills for beginners, solo and with a partner (live)
- Indoor vs outdoor pickleballs explained for beginners (live)
- Stacking in pickleball explained for beginners (live)
- Return of serve in pickleball explained for beginners (live)
- Pickleball court dimensions and lines explained for beginners (live)
- Pickleball faults explained for beginners (live)
- Pickleball singles rules explained for beginners (live)
- Wrong server, wrong receiver, and wrong positions in pickleball explained for beginners (live)
- Pickleball time-outs, injuries, and breaks explained for beginners (live)
- How to hold a pickleball paddle: grips explained for beginners (live)
- Pickleball terms explained for beginners: a glossary (live)
- Pickleball for tennis players: the key rule differences explained (live)
- Pickleball shoes for beginners: court shoes vs running shoes (live)
- How to warm up for pickleball: a simple beginner routine (live)
- Your first pickleball tournament: a beginner's guide (live)
- How to play pickleball: the basic rules for beginners (live)
- Pickleball leagues and ladders for beginners: how they work (live)
- Playing pickleball in the wind: practical tips for beginners (live)
- Volleys in pickleball for beginners (live)
- Common pickleball beginner mistakes and how to fix them (live)
- The Erne and ATP in pickleball explained for beginners (live)
- How to choose a pickleball doubles partner: a US beginner's guide (live)
- Coach Referral Program (live)
- Featured listings (live)

City rollout (only live cities are linked on the site; coming-soon names are plain text):

- West: Orange County, CA (live), Los Angeles, CA (live), San Diego, CA (live), Phoenix, AZ (live), Tucson, AZ (live), Albuquerque, NM (live), Las Vegas, NV (live), Portland, OR (live), Seattle, WA (live), Salt Lake City, UT (live), Denver, CO (live), Boise, ID (live)
- South Central: Austin, TX (live), Dallas, TX (live), Houston, TX (live), San Antonio, TX (live)
- Midwest: Chicago, IL (live), Indianapolis, IN (live), Minneapolis, MN (live), Columbus, OH (live), Milwaukee, WI (live)
- Southeast: Atlanta, GA (live), Nashville, TN (live), Charlotte, NC (live), Raleigh, NC (live), Tampa, FL (live), Orlando, FL (live), Miami, FL (live), Naples, FL (live), Richmond, VA (live)
- Northeast: New York City (live), Boston (live), Philadelphia (live), Pittsburgh (live), Washington, DC (live)

Edit the rollout in `src/rollout.json`. When you add a matching `src/cities/<slug>.json` file, the hub turns that name into a link automatically.

## How to add a city page

1. Copy `src/cities/_template.json` to `src/cities/<slug>.json`. Use a lowercase slug such as `austin-tx` or `orange-county-ca`. Use the same slug already listed in `src/rollout.json` when the city is on the national plan.
2. Fill in `slug`, `name`, `region`, and a short `intro`.
3. Add a venue **only after you verify it on an official city or county parks page, or the venue's own website**. Record the source URL and the date you checked (`YYYY-MM-DD`).
4. Leave a field blank, or say that it was not published, rather than guessing hours, fees, or court counts.
5. Do not copy listings from Pickleheads, CourtSource, Google Maps, or Facebook. OpenStreetMap data is allowed only with ODbL attribution.
6. Keep `"show_aikai_feature": true` unless this city page should omit the AIKAI feature. Most new pages should include it.
7. Run `python3 build.py`. The home page, cities index, and sitemap will pick up the new page.

If you have no verified venues yet, leave `"venues": []`. The city page will still build and will say that listings are being verified.

### Venue fields

- `name`, `address`
- `open_play_times`
- `beginner_friendly_notes`
- `fees`
- `source_url` (required for any published venue)
- `source_label` (optional, a short name for the official page)
- `last_checked` (date you read the official page)
- `court_info` (optional)
- `lights` (`true`, `false`, or `null` if the official page does not say)

## AIKAI feature block

Most new pages should include the reusable AIKAI feature. In Markdown, add this token on its own line, once per page:

```
{{FEATURE:aikai}}
```

The build replaces it with `src/partials/aikai.html`, which links to https://aikai.co and includes this disclosure:

> Disclosure: First Serve is owned by AIKAI Pickleball.

Turn the block on or off for the whole site in `src/config.json`:

```json
"features": {
  "aikai": true
}
```

When `features.aikai` is `false`, the token is removed and city-page features are hidden. For city pages, also set `"show_aikai_feature": true` in the city JSON (the template defaults to true). The About page has a fuller FTC ownership disclosure instead of the product feature block.

## Coach Referral Program

The page at `/coaches/` uses config values for the promo details:

```json
"coach_discount": "15% off",
"coach_commission": "$15 for each referred sale",
"reward_paddle": "a free AIKAI Carbon 11.0 paddle"
```

In `src/pages/coaches.md`, `{{COACH_DISCOUNT}}`, `{{COACH_COMMISSION}}`, and `{{REWARD_PADDLE}}` are replaced at build time. Coaches are assigned one numbered code from COACH-01 through COACH-10, with a matching link in the form `https://aikai.co/discount/COACH-XX`.

## Featured listings

The page at `/featured-listings/` explains the free basic listing and the optional paid placements. Basic listings for parks, public courts, and venues stay free and cannot be bought. A Featured spot on one city page is $29 per month or $290 per year, with a founding price of $19 per month for 12 months. A Coach or Program Profile is $19 per month or $190 per year, with a founding price of $12 per month for 12 months.

Paid placements are labeled Featured or Sponsored, include the line "Paid placement," and sit apart from free listings. The About page states the same rules. No payment is collected on the site.

## Beginner checklist and email signup

Guide pages (`/guides/...`) and city pages (`/cities/<slug>/`) end with a signup form. It posts the email address to Kit. No other fields are collected on the form. The note at `/privacy/` explains what is stored, that signup uses double opt-in, and how to unsubscribe.

The printable checklist is committed at `src/static/checklist/first-serve-beginner-checklist.pdf`. The build copies it to `dist/checklist/first-serve-beginner-checklist.pdf`, published at `https://firstservepickleball.us/checklist/first-serve-beginner-checklist.pdf`. The one-page source used to generate that PDF is `src/checklist/first-serve-beginner-checklist.html`.

## Affiliate links

Edit `src/links.json`. Each key matches a `{{AFFILIATE:key}}` token in the Markdown pages.

```json
{
  "selkirk": { "name": "Selkirk", "url": "" },
  "amazon": { "name": "Amazon", "url": "" }
}
```

Leave `url` empty until Jay approves the affiliate accounts. The build then prints the product name as plain text. When a URL is present, the build turns the token into a sponsored, nofollow link.

## Site name and other config

`src/config.json` holds the site name, owner, tagline, default description, `region_focus`, the `features.aikai` flag, and the coach-program placeholders.

`base_url` (no trailing slash) is the public origin. Canonical tags, `sitemap.xml`, and `robots.txt` use it. `base_path` is the subpath when the site is not at the host root. The build prefixes internal root-relative links (nav, footer, in-page links, and the stylesheet) with it, and leaves external links alone. The published site uses:

```json
"base_url": "https://firstservepickleball.us",
"base_path": ""
```

For a custom domain served at the host root, set `base_url` to that origin and set `base_path` to `""`. Root-relative links then stay `/about/`, `/cities/`, and `/styles.css`.

## Editorial rules

- No tracking scripts.
- Every published venue needs an official source and a last-checked date.
- The About page includes FTC disclosures for AIKAI ownership, affiliate links, and paid placements.
- Basic listings stay free. Paid placements are labeled Featured or Sponsored.
- Most new pages should include `{{FEATURE:aikai}}` (one block per page).
- Avoid em dashes in public copy.
