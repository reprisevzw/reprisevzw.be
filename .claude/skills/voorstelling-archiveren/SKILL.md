---
name: voorstelling-archiveren
description: Archive a Reprise show (voorstelling) on reprisevzw.be after it has been played. Removes ticket links and prices, checks every page that mentions it, and makes sure the live site is rebuilt. Use when the user says a show is over, "afgelopen", "voorbij", "naar het archief", or asks to remove the sales links of a show.
---

# Een voorbije voorstelling archiveren

The site files shows by date by itself (`_includes/voorstellingen.html`):
from the day after `datum`, a build puts the show under `voorbij`, and so on
`/archief`. It drops it from the home page, `/tickets`, "Ook dit seizoen" and
the parking form. The show's own page then shows "Deze voorstelling is voorbij"
instead of prices and the "Koop tickets" button (`_layouts/voorstelling.html`,
`komt == false`). Nothing has to be moved by hand.

What does NOT happen by itself, and is what this skill is for:

## 1. Is the live site rebuilt?

The nightly build (`.github/workflows/pages.yml`, cron `15 3 * * *` UTC) is
delayed a lot by GitHub: it often runs around noon or later, and it sometimes
skips a day. Until a build runs after the show date, the live site still sells
tickets for the show.

```sh
gh run list --workflow pages.yml -L 5
curl -s https://reprisevzw.be/voorstellingen/<slug> | grep -cE 'Koop tickets|voorbij__tekst'
```

If the last successful run started before the day after the show, merging the
PR from step 4 builds the site. Without a PR: `gh workflow run pages.yml`
(ask the user first: it publishes the site).

## 2. Clean up the show file

In `_voorstellingen/<slug>.md`, follow the older archived shows
(`de-padelburen.md`, `de-flandriens.md`):

- Remove `tickets:` (the Roodfluweel link). The layout hides it already, but
  the source should not keep a dead sales link.
- Remove the whole `prijzen:` block.
- Keep `title`, `gezelschap`, `datum`, `affiche`, `cast` and the story.
- Keep `kort`: it gives the description for social media and the feed.
- Do not rename the file or the image: the slug is the URL, and links from
  social media and newsletters point to it.

## 3. Search the rest of the repo

```sh
grep -rniI --exclude-dir={.git,_site,.jekyll-cache,vendor,.bundle,.idea} '<title or slug>' .
grep -rnI --exclude-dir={.git,_site,.jekyll-cache,vendor,.bundle,.idea} '<roodfluweel show uuid>' .
```

Known places a show name turns up outside its own file:

- `privacy.md`: the Umami example ("zoveel bezoekers op de pagina van ...").
  It is still true after the show, so leave it. If you do change it, also
  update `privacy.bijgewerkt` in `_data/reprise.yml`.
- `assets/js/praktisch.js`: a comment with an example. Leave it.
- `_data/reprise.yml`: shared texts. Check that none names the show.

Anything else that hard-codes the show (a banner, a "laatste tickets" text,
a redirect) is to be removed.

## 4. Build and check locally

```sh
JEKYLL_ENV=production TZ=Europe/Brussels bundle exec jekyll build
grep -l '<roodfluweel show uuid>' -r _site     # must print nothing
grep -c 'voorbij__tekst' _site/voorstellingen/<slug>.html   # 1
grep -c '<slug>' _site/archief.html               # >= 1
grep -c '<slug>' _site/index.html _site/tickets.html   # 0
```

A local build uses the current date, so this only works from the day after
the show.

Then commit on a short branch (e.g. `<slug>-archief`) and open a PR, following
the repo's `CLAUDE.md` (author, no attribution, strip the PR footer).

## 5. Outside the repo (tell the user, do not do it)

- Roodfluweel: close the sale for the show, if that did not happen by itself.
- Next show: if this was the last one of the season, the home page and
  `/tickets` show "Het nieuwe seizoen wordt binnenkort aangekondigd".
  Point that out.
- Photos of the evening: ask whether there are any. If so, see step 6.

## 6. Photos of the evening (optional)

An archived show may end with an "Enkele sfeerbeelden" section, see
`de-padelburen.md`. The repo is public, so:

- Look at every photo before adding it. Skip near-duplicates, and photos
  where people in the audience can be recognised.
- Convert to `.webp`, at most 1024 px on the long side, and strip all
  metadata (GPS position, camera, date):
  `cwebp -q 80 -metadata none -resize 1024 0 in.jpg -o out.webp`
  (`-resize 768 0` for a standing photo). Check with `exiftool out.webp`.
- Name them `<slug>-<what>.webp` (`-scene`, `-zaal`, `-groeten`) in
  `assets/images/voorstellingen/<slug>/`.
- Add them below the story, each with a Dutch alt text:

```markdown
### Enkele sfeerbeelden

![Foto van de volle zaal tijdens <Titel>]({{ site.baseurl }}/assets/images/voorstellingen/<slug>/<slug>-zaal.webp)
```
