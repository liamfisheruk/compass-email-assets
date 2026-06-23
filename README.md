# compass-email-assets

Transactional email images for Compass, served via the **jsDelivr CDN**
(`https://cdn.jsdelivr.net/gh/liamfisheruk/compass-email-assets@v1/<file>.png`).

Hosted independently of the Compass app's Vercel project so email clients
(notably iOS Mail) can fetch them without hitting the app's firewall/middleware.
jsDelivr serves complete TLS, `Content-Type: image/png`, and immutable long-cache
headers on tagged refs.

Logos are the padded exports (navy 489×157, white 600×191). To update an image,
replace it, commit, and push a NEW tag (`v2`), then bump `EMAIL_ASSET_BASE` —
jsDelivr caches tagged content permanently.
