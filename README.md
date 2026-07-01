# USPS Print Shop Reference

A free, single-page, searchable reference of USPS information a commercial print shop needs regularly — postage rates (all classes), mailpiece physical standards, presort/automation & mail prep, EDDM, and nonprofit.

**Current rates effective:** July 12, 2026 (PRC Docket R2026-1 / Order 9584).

## Serving

Static site — `index.html` at the repo root. No build step. Deployed on Vercel; every push to the default branch triggers an automatic redeploy.

`vercel.json` enables clean URLs and a 1-hour cache header.

## Updating for a new USPS rate change

1. Rebuild `index.html` with the new figures (USPS publishes ~twice a year).
2. Update the "effective" date in the header and the Data Notes section.
3. Commit and push — Vercel redeploys automatically.

Authoritative source for exact figures: USPS Notice 123 (pe.usps.com). Figures marked ⚠︎ in the page should be confirmed there before quoting.

## Disclaimer

Unofficial reference. USPS®, First-Class Mail®, Priority Mail®, Marketing Mail™, EDDM® and related marks are trademarks of the United States Postal Service. Data compiled from public USPS sources; see the page's Sources section.
