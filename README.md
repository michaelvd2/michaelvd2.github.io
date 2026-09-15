# michaelvd2.github.io

Static site for Michael van Dijk's Mac apps. Plain HTML, no build step, no JavaScript,
no external assets, no analytics, no cookies.

```
index.html                     Michael van Dijk — Mac apps (app list)
widescape/privacy/index.html   → /widescape/privacy/
widescape/support/index.html   → /widescape/support/
ultrawide/privacy/index.html   → redirect stub to /widescape/privacy/
ultrawide/support/index.html   → redirect stub to /widescape/support/
.nojekyll                      serve files as-is, skip Jekyll
```

Each page is self-contained: its CSS is inlined in a `<style>` block in the head, so a page
is one request and works from `file://` as well as over HTTP. The three copies of that block
are identical — change one, change all three. The two `ultrawide/` files are not real pages:
they are meta-refresh stubs left behind by the 2026-09-15 rename (below) and carry no CSS.

## Preview locally

```sh
python3 -m http.server 8774 --directory docs/site
# http://localhost:8774/
```

## Publish (not done yet)

The repo does not exist yet. From this directory:

```sh
gh repo create michaelvd2/michaelvd2.github.io --public --disable-wiki
git init -b main
git add .
git commit -m "Site: privacy and support pages"
git remote add origin git@github.com:michaelvd2/michaelvd2.github.io.git
git push -u origin main
```

Then in the repo: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.
A user site serves at `https://michaelvd2.github.io/` within a minute or two, so the pages land at:

- `https://michaelvd2.github.io/widescape/privacy/`
- `https://michaelvd2.github.io/widescape/support/`

Those are the two URLs App Store Connect asks for (Privacy Policy URL, Support URL), and they are
what `UltrawideLinks` opens from inside the app.

### The `/ultrawide/` stubs

The app was renamed to **Widescape** on 2026-09-15 (LG holds a registered ULTRAWIDE mark for
monitors), and the folder moved with it. The old paths keep working: `ultrawide/privacy/` and
`ultrawide/support/` are meta-refresh stubs pointing at the new ones, with a `canonical` link and a
plain fallback anchor for anyone whose browser ignores the refresh. No JavaScript. Keep them —
the old URLs were live, and a 404 is worse than a redirect. They carry `noindex` so search engines
settle on the real pages.

Issues must stay enabled: both pages route "Report a problem" to
`https://github.com/michaelvd2/michaelvd2.github.io/issues/new`.

## Conventions worth keeping

- **App name appears once per page**, in the `<title>` and in the `<span class="app">` inside
  the `<h1>`. A rename is a two-line edit per page. The folder name is separate from the display
  name — when the 2026-09-15 rename moved it anyway, the old folder stayed behind as stubs rather
  than 404ing links already in the wild.
- **A support email** can be added later: each page carries a single-line
  `<!-- SUPPORT_EMAIL: ... -->` comment at the "Report a problem" section marking the spot.
- **Adding an app**: copy `widescape/` to a new folder, edit the two names per page, and add
  one `<section>` to `index.html`.
- Nothing on these pages is tracked, so nothing needs a cookie banner. Keep it that way.
