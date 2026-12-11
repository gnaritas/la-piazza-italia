# DEPLOY — La Piazza Italia (Forks Township PA)

Card: t_54a3ec7b · Built 2026-12-11 (PST) · Build-only transaction (bank card — no pitch sent here; t1 seat owns the send, gated by the photos gallery card).

## Live
- Demo: https://la-piazza-italia-demo.up.railway.app
- Railway: project 5e913e5d-5349-4411-9109-48c4bafd8430, service c96d2af2-d142-4cda-bf97-eb44d8b44d4c, ws "Ramon Leon's Projects"
- FINAL deploy: 70375262-a7e4-4550-8598-579cfbf3efa7 SUCCESS (supersedes b2b665bc REMOVED / 3a3ab5e6 / 06a1c8c1 / 26f6b521)
- Repo: github.com/gnaritas/la-piazza-italia (public)
- Stack: template v2, 9 pages + thanks/404, railpack node pin, BREVO_API_KEY var set, Tuscan palette (basil #1f3d2e / brick #b7432c / gold #d9a441 / parchment)

## Facts base (all sourced, card body + WFMZ extract cache)
- 1508 Sullivan Trail, Forks Township, PA 18040 (WFMZ street + Nominatim/GBP/health-inspection ZIP; card's 18064 corrected — 18064 = Nazareth PA)
- GBP "La Piazza Italia Ristorante", 301 Town Center Blvd, Easton PA 18040 (fid 0x89c46d00117ca911:0x4437e477d9c15065) = same center property; no phones/hours on listing
- Family: Amadeo Cannito (co-owner/chef, Apulia) + wife Antonella Di Fiore (Sicily); sister shop Di Fiore's Pizzeria, Rte 873 Neffs (difioresitalian.com — never claim it lacks a site)
- Former tenant: Salvatore's Pizza (July 1975 Vito Campanelli → daughter Serena + twin Briana → closed Apr 2025, 49 years)
- Menu (WFMZ): brick-oven pizza (gas + wood fired), 24+ pastas (Bolognese, fettuccine ramagnola, rigatoni alla papalina, orecchiette con salsiccia e friarielli), arancini, mussels, polpette, caponata, carbonara/gnocchi/cacio e pepe, lasagna/manicotti/stuffed shells, gluten-free; hours Tue–Sun 10am–9pm; BYOB; 130+ seats; delivery Grubhub/DoorDash/Slice/Toast
- Opening: soft open possible Thu 12-10, official Fri 12-11, ribbon-cutting January (WFMZ); Nov 19 Opening health inspection (chilichili.net)
- No-site: 8-variant domain matrix dead/homonym (lapiazzaitalia.com = Veneto newspaper); brand SERP = press reprints only; GBP website field empty; registry 0 rows

## Photos-first — HOLD (gallery card required before send)
- shop_photos.py: FEW-PHOTOS rc=5, receipt count 0, photos_available_on_listing 0 (photos/photos_receipt.json)
- Source for gallery: FB page facebook.com/profile.php?id=61591515746483 (opening post w/ photos, logged-out reachable 12-11); IG @lapiazzaitalia_easton secondary
- og.png = press exterior 4fda7944 (navy sign "La Piazza Italia – Cucina Italiana"), 1200×630, 180KB — social share only, not a page gallery
- No /photos section on the site (0 harvested); pitch HOLDs until gallery card lands ≥3 own photos

## Proofs on FINAL container 70375262
- _verify.py PASS 0 fail / 0 warn (maxwt 18.9KB)
- Render sweep: 9 pages × 2 viewports PASS, 0 overflow, 0 console errors (expected 404-route line only)
- /open pixel: 200 image/gif 43B; OPEN + CLICK canonical lines (token la-piazza-italia-final)
- POST /contact → 303 /thanks; MAILSENT <202612111321.20122366124@smtp-relay.mailin.fr> (final container)
- Vision hunt 18 shots: fixed batch = béchamel accents ×3, Sauteed→Sautéed ×3, mobile nav ≤480px fit, footer divider content-width, sticky footer, centered form, Our Story + Send a note label unification; map blank = keyless-iframe harness artifact; remaining flags adjudicated lane-canon (dup Visit, footgrid 1.2/1/1, emoji=inline SVG, © 2026, Forks Town Centers plural = property's real name)
- shop_tz seeded America/New_York (source: card-verified address); tz check rc=0 in-window
