# kingdomtech.uk

The Kingdom Tech UK umbrella site — the front door to the free tools we build
and run for the Church in the UK:

- **Kingdom Connect** — https://kingdomconnect.uk
- **KCBible** — https://kcbible.com
- **Free church websites** — https://freechurchwebsites.co.uk

Plus an honest description of the work we do alongside churches (migrations,
managed communications, and a free digital health check). No prices are
published here; a fixed fee is quoted after a conversation.

## How it is published

Plain static HTML on **GitHub Pages**, served from `main` at `kingdomtech.uk`
(CNAME in the repo, Cloudflare in front of Pages). There is no build step: edit
a file, commit, push, and Pages serves it within a minute or two.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole one-page site: hero, apps, work with us, mission, support, contact |
| `privacy-policy.html` | Privacy notice for this site (contact form, hosting logs) |
| `terms-of-service.html` | Terms covering this site and the paid work |
| `sitemap.xml`, `robots.txt` | Search-engine basics — update `lastmod` when the page changes |
| `images/` | Logo and the Kingdom Connect screenshot used in the OG card |
| `docs/Kingdom-Tech-Site-Review-and-Relaunch.md` | How the site was retired in June 2026 and brought back in December 2026 |

## Editing notes

- The page is one file with an inline stylesheet; design tokens are CSS
  variables at the top (`--gold`, `--teal`, `--purple`, `--bg`, …).
- Sections are revealed on scroll by an `IntersectionObserver` (`.reveal` →
  `.visible`). If a section looks blank in a screenshot, force it with
  `document.querySelectorAll('.reveal').forEach(e=>e.classList.add('visible'))`.
- The contact form posts to **Web3Forms** using the `access_key` hidden input.
  If the key is rotated, change it in `index.html` only.
- Keep the copy honest: nothing is promised here that is not live. Home
  Education and Kingdom Select were promised in 2026 and never shipped; they
  stay off the site until they exist. Kingdom Select is on hold.
