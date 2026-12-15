# HANDOFF — karim-portfolio

Live URL: **https://karim-portfolio-fawn.vercel.app/**
Vercel project name: **karim-portfolio** (team `karimmohamady15`). The project name and the URL suffix differ on purpose: Vercel assigned `karim-portfolio-fawn` because the plain name was taken, and the real domain was read from the project's Domains tab rather than assumed from the project name.

Repo: `karimmohamady15/karim-portfolio` (public). `index.html` on `main` is the whole site. Vercel redeploys on every commit to `main`.

## What the page is

One self-contained Arabic RTL HTML file: the design is the "Merna" portfolio template (hero cover, services carousel, category marquee, six featured project blocks with carousels and a modal, values, process, skills, about, WhatsApp form, footer), with Karim's identity, a teal/amber palette instead of the original maroon, and 206 work cards.

Everything is inline: CSS, JS, and 23 WebP screenshots as base64 data URIs. No build step is required to serve it — Vercel treats it as a static file.

## Source of truth

The page is generated, not hand-edited. The generator lives outside this repo, in the agent workspace under `/downloads/kp/`:

- `build.py` — the generator. Reads the template HTML, swaps identity/copy/palette, rebuilds the project blocks, inlines the screenshots, appends the "كل الأعمال" section from `rows.json`.
- `rows.json` — one object per repo: `name`, `full`, `desc`, `home`, `lang`, `size`, `repo`, `pushed`, plus `cat` (category) and `live` (whether `home` answered 200).
- `shots/*.webp` — the 23 featured screenshots (600 px wide, portrait 600x695, captured at a 1200x1390 viewport).
- `render.py` — builds, inlines the Google fonts locally for offline preview, and screenshots desktop + mobile with headless Chrome.
- `capture.py` — re-captures the 23 featured screenshots.
- `linkcheck.py` — the link content check described below.

If those files are gone, the page can still be maintained by editing `index.html` directly: the featured cards live in the `const BLOCKS = [...]` array inside the page script, and the 183 "كل الأعمال" cards are plain `<a class="allcard">` elements in the `#allworks` section.

## How the repos were enumerated

GitHub's public API, no token needed:

```
curl -s "https://api.github.com/users/Karim-Mohamady-dev/repos?per_page=100&page=1"
curl -s "https://api.github.com/users/Karim-Mohamady-dev/repos?per_page=100&page=2"
curl -s "https://api.github.com/users/Karim-Mohamady-dev/repos?per_page=100&page=3"
curl -s "https://api.github.com/users/karimmohamady15/repos?per_page=100&page=1"
```

Accounts: `Karim-Mohamady-dev` (202 public repos) and `karimmohamady15` (5). `Karim-Mohamady-dev` is the account behind `kk0204375@gmail.com` — that address is the commit author email on its repos, which is how the two were tied together.

Live URLs come from each repo's `homepage` field, not from guessing `<repo>.vercel.app`. 203 repos had a homepage; each was fetched once and 202 answered 200. Repos left off the page: 2 empty (`lumina-dental-demo`, `karim-portfolio` itself) and 2 excluded by name (`merna-portfolio`, `portfolio-factory`).

## Card data structure

The `#allworks` section is grouped in this order: متاجر إلكترونية, مطاعم وكافيهات, لوحات تحكم, ذكاء اصطناعي, تعليمي, صحة وجمال, خدمات وأعمال, أعمال أخرى. Each card is:

```html
<a class="allcard" href="LIVE-OR-REPO-URL" target="_blank" rel="noopener">
  <span class="t">Card title</span>
  <span class="k live">ديمو لايف</span>
</a>
```

- `class="k live"` renders the label green: the link opens a live demo.
- `class="k"` renders it muted: use it for a repo-only card and say so in the label, e.g. `تطبيق full-stack — الكود على GitHub`.
- To add a card, copy one `<a>` block into the right `.allgrid` and bump the count in that group's `<h3><span class="cnt">N</span>`.
- To add a *featured* card (with a screenshot and modal), add an object to `BLOCKS` in the page script and a matching URL → base64 entry in `SHOTMAP`. Screenshots are the only thing that makes the file big, so keep them WebP and around 600 px wide.
- Two per-card overrides exist in `build.py` (`SPECIAL`): voffice and AlShifa-Medical are forced to their live demo URLs, and OmniAI is forced to its repo with the full-stack label.

## Deploy

There is no CLI in this environment. The repo is edited through GitHub's web UI and Vercel redeploys on the commit:

1. Delete the old file: `https://github.com/karimmohamady15/karim-portfolio/delete/main/index.html` → **Commit changes...** → **Commit changes** in the dialog.
2. Upload: `https://github.com/karimmohamady15/karim-portfolio/upload/main` → **Choose your files** → pick `index.html` → **Commit changes**.
3. GitHub stores the upload as `1-index.html`. Rename it: open `/edit/main/1-index.html`, set **File name** to exactly `index.html`, **Commit changes...** → **Commit changes**.
4. Wait ~30 seconds. The domain returns 404 for a few seconds during the swap, then serves the new build. Verify by fetching the URL and checking the byte size matches the file you uploaded.

If you have a token, the same thing is one call: `npx vercel --prod --token $VERCEL_TOKEN` from a checkout of the repo, or `git commit && git push` and let the integration deploy.

## Content check for links

Status codes are not enough: a Vercel login wall answers 200 with a full body. `linkcheck.py` fetches every card link, follows redirects, and reads the served HTML:

- `<title>`, the first ~160 characters of visible text, and the final URL after redirects;
- flags a card when the title/body contains a Vercel login page, a 404/not-found page, a parked-domain notice, or when the title is empty;
- also reports duplicate titles (two cards pointing at one page) and cards that redirect elsewhere.

Last run: 206 cards, all 200, 0 login pages, 0 404s, 0 parked domains, 0 duplicate titles, 0 redirects. 36 of the pages serve only their title in raw HTML and render the rest client-side, so those were opened in a real browser and eyeballed. Note that card titles are repo slugs while sites use brand names ("AI Email Assistant" → "Draftly"), so title-to-name matching produces false alarms; check those by hand.

## Open offer to Karim

Not done, waiting on him: the cards use the English repo slugs as titles ("Admin Dashboard", "AI Prompt Library"). He was offered **Arabic one-line descriptions, or Arabic titles, for the cards whose titles are still English repo slugs** — the same treatment the 23 featured cards got. If he wants it, write the Arabic title/description into `rows.json` (or the `<span class="t">` directly) and redeploy.

## Known constraints

- Vercel's GitHub app on `karimmohamady15` is scoped to selected repositories, so only some repos can be imported; the Karim-Mohamady-dev account is not connected to Vercel at all.
- Do not put his email, home address, unpublished account names, or income on the page. The phone number `+201017238942` is allowed; he asked for it to be there.
