# Sponsorship Programme, Diocese of Guntur

Static website. No build step: open `index.html`, or host the folder as it is.

- `index.html`: all pages, styles and scripts
- `img/`: photos and logos
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`: site icons

## Settings
Near the top of the last script in `index.html`:

- `ENDPOINT`: optional form service URL. Empty means the visitor sends their details by email.
- `MAIL`, `CC`: addresses that receive sponsorship details
- `SITE`: where the PDF booklets are hosted

## Before going live
- Move the PDF booklets, privacy policy and terms from https://gdsp-silk.vercel.app and update the links
- Set `ENDPOINT` so details arrive automatically
