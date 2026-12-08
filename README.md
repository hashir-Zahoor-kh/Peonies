# Peonies & Lilies

An animated SVG bouquet built with anime.js. Cup-shaped ruffled peonies (blush, cream, coral, magenta) and stargazer and white lilies open over about 4 seconds, then the bouquet sways gently. Click it to replay.

**Live site:** https://hashir-zahoor-kh.github.io/Peonies

## Sending it to someone

Open someone's link (see below), tap the envelope, then press **💌 Send flowers** (top-right).
It copies the link of the page you're on, ready to paste into WhatsApp, a text, Instagram or an email.

Write the link with their name and your note; every part is optional:

```
https://hashir-zahoor-kh.github.io/Peonies/?to=Name&from=You&note=I%20miss%20you
```

The recipient sees a sealed envelope, taps it, the bouquet blooms, and a card with the note appears.
The note is part of the link, so anyone with the link can read it.

`og-image.png` is the link-preview picture. Regenerate it after visual changes by serving the folder
and screenshotting `index.html?og=1` at 1200×630.

## Deployment

1. Push to `main` branch on GitHub
2. Repo Settings → Pages → Source: `main`, root `/`
3. Live within ~60 seconds
