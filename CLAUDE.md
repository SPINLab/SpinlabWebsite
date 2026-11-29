# spinlab.vu.nl: instructions for Claude

The site of the Spatial Information Laboratory at Vrije Universiteit Amsterdam. It replaced a WordPress
install. The generator is a trimmed copy of the one behind objectvision.nl (`ObjectVision/ObjectVisionWebsite`),
with its own look: VU colours, real land-use maps, no monospace labels or numbered cards.

The language of the site is English. Some older news items and archived pages are in Dutch and stay so.

## Building and checking

```
pip install -r requirements.txt
python build.py --check    # renders into _site/ and fails on internal links that lead nowhere
python build.py --serve    # and serves it on port 8000
```

There is no test suite. `--check` is the test: a broken link is the failure mode this generator has.
Look at a changed page in a browser too, also at phone width.

Only what ends up in `_site/` is published: pages from `content/`, styling from `theme/`, pictures of the
design from `assets/`, other pictures and the documents from `static/files/`. Anything else is in git but not
on the site.

## How it fits together

| where | what |
|---|---|
| `content/` | one markdown file per page; the folders follow the url. `news/` files start with their date, which stays out of the url |
| `data/people.yaml` | the People page |
| `data/publications_latest.json` | recent publications from the research portal; refreshed at each build by `tools/fetch_pure.py`, and this committed copy is the fallback when the portal refuses |
| `data/redirects.yaml` | old addresses. Pages get a small html page at the old address; files are sent on by a script on the 404 page, because GitHub Pages has no server-side redirects |
| `theme/` | the two page templates and the stylesheet |
| `tools/make_maps.py` | draws the map pictures in `assets/map/`; needs the CBS land-use raster, which is not in the repository |

A page uses these tokens on a line of their own: `{{news}}`, `{{news:theme}}`, `{{chips}}`, `{{people}}`,
`{{publications}}`, `{{publications:theme}}`, `{{theses}}`, `{{children}}`. `{{publications:theme}}` picks from the portal's
list by the words in `THEME_WORDS` in `build.py`. The side menu and the breadcrumbs come from the folder structure, so a
new page appears there without further work. The top menu is `NAV` in `build.py`.

A page with `archived: true` in its front matter shows a notice that it is no longer updated, with a link to
the nearest page above it that is current. `banner: name` puts a map from `assets/map/` on top of a page.

Research has its six themes side by side plus the archive, and Tools is a section of its own. Keep the tree that shallow: a page belongs under the section a visitor would look for it in, because the side menu and the breadcrumbs follow the folders.

## Theses

The theses are the main reason this site exists: they are handed in at the university but not published
anywhere else, so this is the only place where they are public. Treat their addresses as permanent, and do
not change the `slug` of a thesis that is online.

`data/theses.yaml` is the list. Each thesis with a pdf gets its own page under `/supervised-theses/`, with
the `citation_*` tags Google Scholar reads, and a place in the sitemap and the search index. The pdfs are in
`static/files/theses/`. `.github/workflows/thesis-from-issue.yml` adds one from the Thesis form. Students give
permission for publication when they hand in their thesis at the VU, and the form asks to confirm that.

## Documents

Link to a DOI or to the research portal rather than hosting a pdf. What has no other home is a document in
`static/files/`, which the site serves under `/files/`.

Names are in lower case with hyphens, without accents, spaces or brackets, because they are web addresses: a space
turns into `%20`, and on the server a capital makes a different address. The nice form of a title is on the page.

| folder | name | example |
|---|---|---|
| `/files/theses/` | author-year-title, the same as the address of its page | `dekkers-2001-what-about-wireless.pdf` |
| `/files/publications/` | first author-year-title | `dekkers-2008-monetary-valuation-of-aircraft-noise.pdf` |
| `/files/projects/` | project-what-date | `wastecosmart-leaflet-2014-11-21.pdf` |
| `/files/teaching/course/` | what-date | `exercise-game-of-life-2006-12-01.pdf` |

Of a title only the part before a colon goes in the name, up to about 55 characters. The date is the date of that
version of the document, not the date it was placed. A new version goes next to the old one under its own date, and
the page links to the newest, so a link to the page is always current. Theses and publications are finished and only
have their year.

The documents are in git, because GitHub Pages serves only what is in the build. Pictures in `static/files/` are
at most 1600 pixels on the long side. GitHub refuses a file over 100 MB, and a Pages site may be at most 1 GB; in
November 2026 the site was 431 MB, and the theses of 2016–2025 added about 16 MB a year. The build warns
when the site passes `SITE_WARN_MB` or a file passes `FILE_WARN_MB`. The pdfs are kept as they were handed in:
in November 2026 bringing their pictures back to 150 dpi would have saved about a fifth of the twenty largest.

An address on the old site has to keep working: when a document that was on the old site changes name, its line in
`files:` in `data/redirects.yaml` changes along.

To remove a thesis: delete its block from `data/theses.yaml` and its pdf, and commit both. If it came in through
the form, delete that issue too, because the pdf is attached to it. The pdf then stays in the history of the
repository, which is public. When the author wants it gone for good, rewrite the history with `git filter-repo
--path static/files/theses/NAME.pdf --invert-paths`, force-push `main`, and ask GitHub Support to clear the cached
views of the old commits.

## Publishing

`.github/workflows/build-and-deploy.yml` builds the site and publishes it with GitHub Pages; a push to `main`
publishes. Under Settings > Pages the source is "GitHub Actions". GitHub Pages sets no headers of our own, so the
security policy is a `<meta>` tag in the two templates. Until spinlab.vu.nl points to GitHub the site lives at the
address Pages gives the repository, and the repository variable `PREVIEW_FOLDER` (the name of the repository)
makes the build put that folder before every link and mark the pages as a preview:

```
python build.py --preview SpinlabWebsite --check   # the same build on this machine, in _preview/SpinlabWebsite/
```

`.github/workflows/news-from-issue.yml` turns an issue made with the News item form into a page when
somebody adds the label `publish`, and `thesis-from-issue.yml` does the same for a thesis. The labels `publish`,
`news` and `thesis` have to exist in the repository. The issue text is untrusted
input: it goes in through environment variables and only ever ends up in a markdown file.

## Before going live

- `data/people.yaml` has `verified: false`: it is the list the old site showed in June 2026, the last copy in the Internet Archive. The build warns until it has been checked.
- VU IT points spinlab.vu.nl to GitHub Pages, the way rdm.vu.nl points to `ubvu/open-handbook`. Then delete the variable `PREVIEW_FOLDER` and enter spinlab.vu.nl as the custom domain under Settings > Pages, with "Enforce HTTPS".
- Set `SITE_URL` right if the address changes.

The conversion from WordPress was one-off and its scripts are not in this repository. `content/` is now the
source; a full copy of the old site was kept outside the repository.
