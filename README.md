# social-safety-express



Posts about fake accounts, plus tools to check suspicious ones. This repo is a Express server for social media users, with the face search widget on the page.

> Written for a real page, kept deliberately small.

## Setup

1. `npm install`
2. `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A tiny Express app that renders the page with the widgets, plus `/health`. `widgetHtml()` is exported so you can reuse it in your own templates.

## Good to know

- If you add helmet or a CSP, allow https://www.faceseek.online for scripts.
- The referral code is stripped to letters, digits, dash and underscore before it reaches the page.

Report fake accounts; do not engage.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- EJS templates
- Per-route widget choice
- Docker file

## See also

This repo is the local, do-it-yourself version. The hosted demo lives at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

## License

MIT
