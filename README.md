# Babe + Raphy Release 6.3 — Live Google Sheets CMS

This release fixes the live CMS connection by using same-origin Cloudflare Pages Functions as secure Google Sheets proxies.

## Deploy
Upload/replace **all files and folders** in GitHub, including the new `functions` folder, then commit to `main`.

Important files/folders:
- `functions/api/products.js`
- `functions/api/reviews.js`
- `assets/js/config.js`
- `assets/js/app.js`

## Products sheet headers supported
`Title | Category | Description | Image Link | Featured | Recently Delivered | Hidden | School | Mascot | Tags`

Notes:
- `School` is shown under **Teachers & Schools**.
- `Featured`: YES shows it in Featured Designs.
- `Recently Delivered`: YES shows it in Recently Delivered. Any non-empty value except NO/FALSE also works.
- `Hidden`: YES hides the row; NO or blank shows it.
- Normal Google Drive share links are converted automatically.

## Reviews sheet headers supported
`Name | Stars | Review | Photo URL | Approved`

Only rows with `Approved = YES` display.

## Quick test after deployment
- Open `https://babeplusraphy.com/api/products` — you should see CSV text.
- Open `https://babeplusraphy.com/api/reviews` — you should see CSV text.
- Then hard refresh the homepage.
