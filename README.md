# ballentine-insurance-reporting

GOAL reporting for **Ballentine Insurance Group**, deployed as a static site on Vercel.

## Contents

| Path | Page |
| --- | --- |
| `index.html` | GOAL Reports |
| `reports/blended-campaign-performance-last-60-days.html` | Blended Campaign Performance, last 60 days (Oct 10 to Dec 8, 2026) |
| `reports/auto-campaign-performance-last-60-days.html` | Auto Campaign Performance, last 60 days |
| `reports/home-campaign-performance-last-60-days.html` | Home Campaign Performance, last 60 days |
| `reports/auto-campaign-configuration-2026-10-01.html` | Auto (Homeowner) Campaign Configuration 2026-10-01 |
| `reports/home-campaign-configuration-2026-10-01.html` | Home Campaign Configuration 2026-10-01 |
| `reports/phone-system-comparison-2026-10-01.html` | Phone System Comparison 2026-10-01 |

Homepage: `index.html` (report hub). Each report is a single self-contained HTML file. The only
external request is the Sora/Outfit (performance reports and hub) or Inter (setup reports) webfont from Google Fonts. There is no build step and
there are no dependencies.

## Deploying on Vercel

`vercel.json` serves the repo root as a static site (`framework: null`,
`outputDirectory: "."`, `cleanUrls: true`), so `/reports/<name>` works without the
`.html` extension. The Vercel project is connected to this repo: every push to `main`
publishes to production, and every other branch or PR gets its own preview URL.

Search engines are blocked with an `X-Robots-Tag: noindex` header and `robots.txt`
because these are client reports.

## Adding another report

Put the new HTML file in `reports/` with a lowercase, hyphenated name, add a link
to it from `index.html`, then commit and push.

## Previewing locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Keeping lead data out of deploys

`.vercelignore` excludes `imports/` and any `.csv`, so disposition files with lead details never ship.
