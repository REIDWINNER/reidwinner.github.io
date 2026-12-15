# reidwinner.github.io

This repository hosts the landing page and the privacy policy for **나의 하루 노트 (My Daily Note)** — a private diary that keeps your health, secrets, promises, thoughts, reflections, and memories encrypted on your phone only.

- Landing page: <https://reidwinner.github.io/>
- Privacy Policy / 개인정보처리방침: <https://reidwinner.github.io/privacy/>
- Contact: <reidwinner@gmail.com>

## How it is served

GitHub Pages publishes the `main` branch root (legacy build, HTTPS enforced). The site is plain static HTML with no build step and no external assets, so nothing needs to be generated before pushing.

| Path | Page |
| --- | --- |
| `/index.html` | Landing page (Korean + English) |
| `/privacy/index.html` | Privacy Policy (English + Korean) |

Android releases are not published yet; the Google Play link on the landing page will be added once the app is released.

## Editing

Edit the HTML file directly and commit to `main`. The Pages workflow rebuilds automatically within about a minute. Keep `/privacy/index.html` consistent with what the app actually does — Google Play's Data safety form must match it.
