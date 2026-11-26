# fondaco.us

Static site for Fondaco. Plain HTML and CSS, no build step. Served by GitHub Pages.

## Pages

| URL | File |
|---|---|
| https://fondaco.us/ | `index.html` |
| https://fondaco.us/privacy/ | `privacy/index.html` |
| https://fondaco.us/terms/ | `terms/index.html` |
| https://fondaco.us/support/ | `support/index.html` |
| https://fondaco.us/quickbooks-disconnected/ | `quickbooks-disconnected/index.html` |

Each page is a complete file, so a header or footer change must be made in every page.
When the Privacy Policy or Terms change, update the effective date on that page.

## Preview

Run from this folder, then open http://localhost:8765 (links are root-relative, so opening the files directly will not work):

    python3 -m http.server 8765

## Publish

1. Push these files to the root of a public repository (include `.nojekyll` and `CNAME`).
2. Repository Settings > Pages: deploy from the `main` branch, folder `/ (root)`. Custom domain: `fondaco.us`.
3. DNS for fondaco.us. Replace only the parking records for `@` and `www`. Leave all other records alone.

   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | `rose-labs-tech.github.io.` |

4. After GitHub issues the certificate, turn on **Enforce HTTPS**.
