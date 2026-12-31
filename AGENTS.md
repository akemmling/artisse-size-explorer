# Artisse size explorer - handover for any AI or new chat

## What it is
Static public web page (GitHub Pages, artisse-size-explorer.ak-apps.de) that turns the Artisse sizing sheet into a continuous width/height chart. Summary head for any AI; details below.

## Rules
- Public repo: nothing private, no patient data, no secrets in files.
- Update the build stamp, JSON-LD `dateModified` and sitemap `lastmod` with every content commit.
- Keep the short disclaimer line (with the Medtronic disclosure and the link to the full disclaimer in `legal.html#disclaimer`) and the footer link "Legal notice, disclaimer & privacy" on every page; the full disclaimer lives only in `legal.html` (since 2026-12-31). (Replaced the old "not affiliated with Medtronic" rule, 2026-12-31, branch legal-draft.)

## Privacy class
`none` — public page, public data.

## Runs on
`any`

## Where things live
- GitHub akemmling/artisse-size-explorer (public); folder ~/Dropbox/Scripte-/artisse-size-explorer.
- Memory: ~/Dropbox/Claude/project-memory/artisse-size-explorer. Wiki topic: artisse-size-explorer.

## Build and test
No build; open `index.html`. Deploy = push to main (Pages).

## Current state and open items
Live; open review items in the "Stand 2026-11-01" bullet below. Legal page live since 2026-12-31 (`legal.html`, footer link on both pages), see the "Stand 2026-12-31" bullet. Google indexing (2026-12-10): site side verified clean (robots.txt added, repo homepage moved to the new domain); remaining steps are in Search Console and Zenodo, see the "Stand 2026-12-10" bullet.

---

Static web page (GitHub Pages: https://artisse-size-explorer.ak-apps.de/) that turns the Artisse intrasaccular
device sizing sheet into a continuous width/height chart (scissor-braid model `H² + α²·W² = L²`, exact at the two published
points per device). Author: Prof. André Kemmling. DOI 10.5281/zenodo.22037111 (cite the archived version). Public repo:
nothing private, no patient data, no secrets in files.

- `index.html` - the explorer; self-contained (no build, no dependencies, works offline). There is no build step and no `.version` file: the build stamp `vYYYYMMDDHHMM` is hard-coded in the header of `index.html` and `background.html` (`<span class="version">`); update it, the JSON-LD `dateModified` in `index.html` and both `<lastmod>` in `sitemap.xml` with every content commit.
- `background.html` - methods and sources. `legal.html` - Impressum, Medtronic disclosure, privacy policy (since 2026-12-31). `og-card.png`, `sitemap.xml`, `CITATION.cff`, `LICENCE`.
- `googlea8408cbf96a1ebee.html`, `423954e651654dc4b69779f01a4993fb.txt` - site verification files; keep.
- `stats/community.json` - anonymous visitor counts, written every 6 hours by `.github/workflows/community-stats.yml`
  running `scripts/fetch_community_stats.py` (GoatCounter; token only as the Actions secret GOATCOUNTER_TOKEN).
- Deploy = push to main (Pages). Custom domain `artisse-size-explorer.ak-apps.de` since 2026-10-20: `CNAME` file in the repo + a DNS-only CNAME to akemmling.github.io in the ak-apps.de zone (Cloudflare, account akemmling@gmail.com). The old akemmling.github.io/artisse-size-explorer/ address redirects. Keep the short disclaimer line and the `legal.html` footer link on every page.
- Commit and push after each change; this repo is the only source.
- Growth plan (2026-10-31, ~/Downloads/artisse-growth-plan_v1.md, review due 2026-11-28): the device table is JS-rendered, so the static "published numbers" section (20-size table, FAQ, FAQPage JSON-LD) and `llms.txt` exist for crawlers and AI assistants; keep them in sync with the `devices` array. Videos the user sends get a VideoObject entry each.
- Stand 2026-11-01 (code review, approved items landed): 4082323 `fetch_community_stats.py` writes `stats/community.json` only when the numbers changed, so the 6-hourly workflow no longer commits (and redeploys Pages) for a new timestamp; 9426f0f `scripts/__pycache__` untracked; 832a664 accessibility: `--faint` raised to 4.58:1 (light, page background) / 4.61:1 (dark, cards), range inputs 28 px tall, `#match-info` aria-live, column header row no longer aria-hidden, layout verified unchanged by pixel compare at 390 and 1200 px; 9e503c4 build stamp v202611011730 in both pages, JSON-LD `dateModified` and sitemap `lastmod` 2026-11-01. The 20 devices still reproduce both published points exactly. Open (not approved yet): README line 40 says "no network requests" although the page loads the GoatCounter beacon and fetches `stats/community.json`; the FAQPage JSON-LD (4 questions) and the visible FAQ (3, different wording) should be identical or the schema dropped, `llms.txt` has no `##` sections, the `<title>` is 82 characters; the matcher accepts widths below the modelled range (0 or negative) and still recommends sizes, and `inRange`, `EPS`, `HTOL` in `index.html` are unused.
- Stand 2026-12-10 (Google does not find the new domain): f163540 adds `robots.txt` (allow all, names the sitemap), build stamp v202612101200, lastmod 2026-12-10; GitHub repo homepage field changed from the github.io address to the new domain; IndexNow pinged. Independent check: robots/sitemap 200, no noindex, canonical/og:url/JSON-LD on the new domain, all old and http URLs 301 to the matching new URL, no github.io reference in served files. Open for André: (1) GSC: start page still has Google-chosen canonical = github.io (last crawl 2026-10-20), indexing re-requested 2026-12-10, background.html already canonical on the new domain; also request indexing of the old github.io URL in the old property, re-check ~2026-12-24; (2) the published Zenodo record (DOI 10.5281/zenodo.22037133) still links the github.io URL - `.zenodo.json` already has the new one, so a new GitHub release (v1.2) or an edit on zenodo.org fixes it; (3) backlinks (LinkedIn, ORCID, UKGM) to the new domain.
- Stand 2026-12-31 (legal page, merged to main as 8996111 on André's go, live and checked: legal.html 200, footer link, stamp v202612311200, sitemap; branch deleted): new `legal.html` (Impressum per § 5 DDG / § 18(1) MStV, Medtronic disclosure, privacy policy: GitHub Pages hosting, GoatCounter, no cookies, email, external links, rights incl. Art. 21 objection, generic supervisory-authority line), footer link on index and background, disclaimer extended (geometric comparison only, not a medical device / CDS, trademarks), liability paragraph replaced, "not affiliated" replaced by the disclosure everywhere (pages, llms.txt, README, .zenodo.json, FAQ JSON-LD), matcher label kept "Match aneurysm" (André), result line "Consider ..." also kept (André); "geometric" wording removed everywhere on André's word (the fit is not static): "sizes that may be fitting candidates", "A match does not confirm clinical suitability" (calculation unchanged), privacy footer and visitor caption no longer claim "no personal data" / "no consent banner". Build stamp v202612311200, dateModified and sitemap 2026-12-31, legal.html added to the sitemap. Address set to c/o Clinic for Neuroradiology, UKGM, Baldingerstraße, 35043 Marburg, no phone; US-transfer sentence and safeguard dropped (André, 2026-12-31). Confirmed by André 2026-12-31: paid Medtronic consultant, tool developed independently, site and YouTube operated personally; GoatCounter individual pageview collection is off. Still open: GoatCounter DPA availability; MDR question for UKGM regulatory office (wording does not settle it). YouTube disclaimer pasted by André after legal.html is live. Later the same day on André's word: right-to-object as a plain paragraph (no box), supervisory authority not named (international page; pragmatic, own-side protection is the aim). Then (André, 2026-12-31): full disclaimer moved to `legal.html#disclaimer` (page now "Legal notice, disclaimer & privacy"); index and background keep a one-line disclaimer with disclosure and link.
