# Kingdom Tech site — review and relaunch brief

**Prepared 31 December 2026 · relaunched the same evening — see §6**

---

## 1. What is live right now (verified 31 Dec 2026)

`https://kingdomtech.uk/` returns **200** from GitHub Pages (server: cloudflare / GitHub, `last-modified 12 Jun 2026`), and the whole page is:

> ✦ Kingdom Tech UK is no longer operational

That is the only content. Everything else is the page shell that survived the June deletion: the full stylesheet, the fonts, the Open Graph block, and a canonical link. The `<title>`, meta description and OG image still sell "Building Apps for the Kingdom of God" — so a search result or a link preview promises a company the page then says does not exist. There is no `<h1>`, no navigation, no footer, no contact route.

Supporting files are untouched from April 2026 and now stale:

| File | State |
|---|---|
| `sitemap.xml` | lists `/`, `/privacy-policy.html`, `/terms-of-service.html` — `lastmod 2026-04-09` |
| `robots.txt` | allow-all, points at the sitemap (fine) |
| `privacy-policy.html` | "Last updated: 25th Oct 2025"; still describes Kingdom Tech as providing "technology and digital support services to churches and ministries"; names Google Workspace and Cloudways as processors |
| `terms-of-service.html` | last touched 9 Apr 2026 |
| `README.md` | still the original "static clone of the provided homepage" note from Feb 2026 |
| `CNAME` | `kingdomtech.uk` — the domain is still pointed at Pages and still owned |
| `images/` | five files: logo, KC snapshot, bible-open, a lifespring.global snapshot, an unnamed photo |

No analytics, no form, no search-console evidence in the repo, and no indexed results returned for `site:kingdomtech.uk` from the search backend used today.

---

## 2. Git history — four eras in eighteen commits

Repository: `github.com/kingdomtech777/kingdom-tech` (public, `main`, single branch).

| # | Commit | Date | What changed |
|---|---|---|---|
| 1 | `8c31dde` Initial static site for Kingdom Tech | 5 Feb 2026 | Static rebuild of a WordPress site: About / Services / Our Work / Contact |
| 2 | `403e285` Apply latest site edits | 5 Feb 2026 | Carousel, accordions, legal pages, contact embed |
| 3 | `e024d50`, `1a390bc`, `adc4128`, `034b98f`, `f58a619` | 5 Feb 2026 | CNAME, image paths, robots/sitemap, contact iframe sizing, click fix |
| 4 | `d62409f` … `ca3a3ae` (5 commits) | 25 Feb 2026 | Five rounds of mobile work on the "Our Work" carousel |
| 5 | **`a5d67b1` Rebuild for app development focus** | **9 Apr 2026** | **Full rewrite.** Agency/services site replaced by a product portfolio: Our Apps / Mission / Contact / Support |
| 6 | `5b4d9e5` Updated meta and some page data | 16 Apr 2026 | Meta refresh |
| 7 | `4ddb3e2` update KC description, support links to ko-fi | 19 May 2026 | New KC copy; Ko-fi replaces the previous giving route |
| 8 | `7691634` contact form with Web3Forms | 22 May 2026 | Real async contact form (no iframe) + `bf1292f`, `b30e97b` validation fixes |
| 9 | **`5fd30f5` Removed site content** | **12 Jun 2026** | **408 lines deleted, one line added: the "no longer operational" badge.** Nothing else touched |

**What the June commit did and did not do:** it removed the body only. Styles, meta, OG, sitemap, privacy, terms and images were left in place — which is why the page still advertises itself to crawlers and social cards exactly as it did in May. There is no note in the repo explaining the decision; the record is the commit message and the date.

### Era A — the agency site (5–25 Feb 2026)

Title: *"Technology Solutions for Churches and Ministries"*. Sections: About, Services, Our Work, Contact. It sold **services**: website design and development, hosting management, domain and email setup, analytics, newsletter systems, online giving, livestream setup, sermon archives, calendar integration, ChMS support, member portals, technical advice. "Our Work" was a card carousel of client projects (Kingdom Connect first, plus a lifespring.global snapshot).

This is the shape the business research has now come back round to.

### Era B — the product portfolio (9 Apr – 22 May 2026)

Title: *"Building Apps for the Kingdom of God"*. Sections: hero, Our Applications, Mission, Support, Contact, footer. Copy as last written:

- **Hero** — "Purposeful technology serving the body of Christ — connecting churches, equipping families, and celebrating human creativity to the glory of God."
- **Kingdom Connect** — badged **Live Now**: "The UK's trusted Christian platform… Find a church, discover local events, and explore the wider Christian community. Built for the whole Church, free to use, and growing every day." Feature chips: Church Directory · Christian Events · Venues & Ministries · UK-wide · Free to use.
- **Home Education** — badged **In Development**: a platform for Christian home-educating families; curriculum planning and progress tracking, community and resource sharing, faith-centred foundations.
- **Kingdom Select** — badged **Coming Soon**: a creative platform where every piece of content is entirely human-created, "No AI. Just Spirit-led talent."
- **Mission** — Colossians 3:17, then: "Not technology for its own sake — but applications with meaning… does this serve God's people well?"
- **Support** — Ko-fi, framed entirely as supporting Kingdom Connect ("free for everyone and always will be").
- **Contact** — form with a Reason dropdown (General / Kingdom Connect / Collaboration / Bug / Support / Other) posting to Web3Forms.

### Era C — the placeholder (12 Jun 2026 → now)

One badge, on an otherwise empty dark page.

---

## 3. Where the estate actually stands now (31 Dec 2026)

| Property | State today | Role |
|---|---|---|
| `kingdomconnect.uk` | live, ~884 uniques/day (~26,500 visitor-days/mo) | Directory, church websites/Church Plus, Circles, Bible tools, Events |
| `kcbible.com` | live (Phase 1 front door, Dec 2026), ~662 uniques/day (~20,000 visitor-days/mo) | Second front door to the same Bible app; free-forever credibility |
| `freechurchwebsites.co.uk` | live; 190 churches published, 451 in the research queue | Growth engine and Plus conversion funnel |
| `mercy-flow.com` | live (static site, Cloudflare Pages/Pages-style, rebuilt 31 Dec 2026) | Evangelism and discipleship ministry: evangelise → connect → baptise → disciple |
| `kingdomtech.uk` | **200 OK, one badge** | Operated the estate; still the email domain (`projects@`, `admin@`, `hello@kingdomtech.uk`) |
| `kingdomselect.com` | domain parked | Serve lives inside KC at `/serve`; no separate brand |
| Revenue docs (28 Dec 2026) | `business-research/ideas-review/` | Retainers ("Kingdom Tech, but a product"), £750 migrations, Church Plus conversions, advertising rate card, Kingdom Select commissioning offer |
| Local console | `kc-agent-console` (127.0.0.1:3300) | Tracks agent automations, candidates, QA findings, backup |

So the platform estate is healthy and public — and the **company** front door is the one piece switched off. The domain is still the one the owner's email runs on, and it is still the name that appears above everything: KC's own admin and super-admin identities are `@kingdomtech.uk` addresses.

### How a revived kingdomtech.uk fits

Three coherent roles, and they are not mutually exclusive:

1. **The operator's front door (umbrella).** "Kingdom Tech builds and runs [KC], [KCBible], [Mercy Flow], [free church websites]." Answers "who is behind this and can I trust them" for a church leader or a partner. Cheap to run, and the estate is now big enough to justify it: four live properties, 1,550 uniques/day.
2. **The services brand (revenue).** The 28 Dec research puts church migrations (£750) and retainers (£149/£249) as the Q1 cash engine, explicitly naming it *"Kingdom Tech, but a product"*. That offer needs a page: what it is, what it costs, who it is not for, and a way to book a 30-minute digital health check. **Nothing on the public web sells it today.**
3. **The ministry statement (mission).** The Colossians 3:17 / "faith meets function" identity that the Bible app's credibility rests on. Worth keeping — the research explicitly says the free-forever story is the best sales asset, and it only works while it is true.

What it should **not** go back to without a decision: the two promises that died — **Home Education** (in development since before June, no artefact in any repo) and **Kingdom Select** (now deliberately parked; `kingdomselect.com` sits unused and Serve replaced it inside KC).

---

## 4. What a relaunch actually needs

| Item | Detail |
|---|---|
| Content | Restore or rewrite. `git revert 5fd30f5` restores the May 2026 body in one commit; `git show 7691634:index.html` is the clean copy |
| Copy refresh | KC copy is ~19 months of product behind (no KCBible, no free church websites, no Bible study depth); the KC screenshot is the old UI |
| Contact form | Web3Forms key `75987017-…-ec11a5a062cb` is in the page (public by design) — worth confirming it still routes to a monitored inbox before publishing |
| Support link | `ko-fi.com/kingdomconnect` is behind Cloudflare bot-check; confirm the page is still active, or point at KC's own Supporter route instead |
| Legal | Privacy policy is 14 months stale, still describes the agency, and still names Google Workspace/Cloudways; terms untouched since April |
| SEO | sitemap `lastmod` and README need updating; OG image should be the estate, not one product |
| Analytics | none — a relaunch is the moment to pick one (KC already has its own) |
| Deploy | push to `main` → GitHub Pages serves within a minute or two. Nothing on this site is behind the "never touch the live platform" rule, but the push is the owner's call |

---

## 5. Open questions for the owner

1. **Which role?** Umbrella only, services brand only, or umbrella + a services page (recommended)?
2. **Restore or rebuild?** Revert the May 2026 page as the starting point, or write it fresh in the same visual language?
3. **Services on the site now**, with prices and a health-check booking — or hold the offer back until Q1 selling starts?
4. **Home Education and Kingdom Select**: leave off, mention as "exploring", or keep the old "coming soon" badges?
5. **Who pushes?** Prepare on a branch with a local preview for approval, then owner pushes — or agent commits and pushes to Pages?

---

## 6. What was done — 31 December 2026

Relaunched the same evening, commit `1219d4f`, pushed to `main`, live on GitHub Pages.

**Decisions taken (owner-approved):** the site returns as the umbrella front door with a services section; Kingdom Select stays on hold and Home Education stays off (neither shipped, so neither is promised); prices are deliberately absent — a fixed fee is quoted after a conversation.

**What changed from the May 2026 page:**

- The "no longer operational" notice is gone and the body is restored from `b30e97b`.
- **KCBible** added as a live product (copy taken from the live site: every chapter, faithful translations, search, original-language words, reflections, no account, no adverts, free forever).
- **Church Websites** added as a live product card, pointing at `freechurchwebsites.co.uk`.
- **Kingdom Connect** copy refreshed: church websites, Circles, and the Bible tools now sit in the description rather than only KC's directory role.
- **Home Education and Kingdom Select removed.** The "Coming Next" band is now "Also live".
- **New "Work With Us" section**: migration and launch, managed communications, and a free 30-minute digital health check — written as the research's honesty play ("we do not sell websites"), with no prices and no claim of capacity we do not have.
- Contact reasons and copy updated for the three products; the form itself and its Web3Forms key are unchanged.
- Title, description, Open Graph and Twitter cards rewritten; `Organization` structured data added.
- Privacy notice rewritten for the site as it now works (contact form via Web3Forms, hosting logs via GitHub Pages and Cloudflare, no analytics, 24-month retention, ICO route). Terms refreshed with a clause covering paid work and the separate terms of the services.
- `sitemap.xml` `lastmod` and `README.md` updated.

**Verified live:** 200 at `https://kingdomtech.uk/`; six sections render (hero, apps, work, mission, support, contact); the three product links and Ko-fi resolve; the contact form's client-side validation fires correctly and the select carries the new reasons; privacy and terms serve with the new dates; OG image and robots return 200; no trace of the old notice.

**Still open:** the Web3Forms key (`75987017-…`) needs one live test message; Mercy Flow is not listed on the site (it is a ministry site, not an app) — worth a decision; and `kingdomtech.uk` should be submitted in Search Console now that the page has real content again.
