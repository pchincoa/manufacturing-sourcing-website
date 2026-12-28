# Manufacturing Sourcing Partners

Static multilingual website for an international manufacturing sourcing consultancy.

## Language structure

Public content is published under localized directories:

- `/en/` for English
- `/de/` for German
- `/es/` for Spanish

The root `index.html` is intentionally lightweight and sends users safely to `/en/` while still offering manual language links when JavaScript or meta refresh is unavailable. No IP-based language redirect is used.

## Local preview

Run any static web server from the repository root, for example:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Updating the brand

Shared brand values are held in `config/brand.js`. Update that file to change the company name, tagline, public domain, contact email, logo reference, and main color palette across the site.


## Machinery-first V1 (review branch)

- Introduces a multilingual machinery-sourcing landing page and reorients the three homepages around two commercial lines, machinery and custom manufacturing.
- Text only on the new pages. No model-specific product listings, manufacturer images, videos, prices, stock claims, or authorized-distributor claims.
- The inquiry pages use explicit `mailto:` templates to the verified MSP mailbox. Nothing is submitted automatically and file attachments are added by the sender in their email client. Existing fabrication capability pages remain in place.
- The proposal deliberately keeps the existing staging `noindex,nofollow` and robots restrictions. Before commercial launch: confirm the final host and public domain, update canonical and alternate URLs, sitemap and brand settings together, check legal/privacy and commercial disclosures, and then enable indexing. Configure Search Console and test a real inquiry. A server-backed form may be added later.
