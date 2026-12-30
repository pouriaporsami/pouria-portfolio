# Pouria Poursami Haghani

Explore work by discipline and open the corresponding demos.

![Desktop preview](preview.png)

## Run locally

Open index.html in a browser. Keep the work folder beside it. Optional local server: python -m http.server 8000 --bind 127.0.0.1.

Set the published map in index.html only after verifying each repository. The default résumé action opens an email request. Add approved PDF paths in resumes only after explicit permission. Keep the entire work tree when publishing.

## Implementation

HTML · CSS · JavaScript

Static pages use relative links. Local resume controls stay outside the public distribution.

## Reproduce the check

Switch between Design, Data and Front-end and verify the gallery changes. Open any project from each section.

Run the snapshot test from this folder with Node and Playwright installed. Use npm install --no-save playwright, npx playwright install chromium, then node smoke.cjs. To use installed Chrome instead, set CHROME=1 first. This checks the bundled demo, not a development server.

## Recorded result

The browser scenario passed in Chrome with a desktop layout check at 1280px and a mobile width check at 390px. A clean registry install was not tested.

[Mobile capture](mobile.png) · [راهنمای فارسی](GUIDE.fa.md)

This independent portfolio sample was generated with AI assistance. It is not a commissioned client project. See LICENSE for usage terms.
