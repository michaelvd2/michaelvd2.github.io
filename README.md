# michaelvd2.github.io

Static site for Michael van Dijk's Mac apps. Plain HTML, no build step, no JavaScript,
no external assets, no analytics, no cookies.

```
index.html                     Michael van Dijk — Mac apps (app list)
ultrawide/privacy/index.html   → /ultrawide/privacy/
ultrawide/support/index.html   → /ultrawide/support/
.nojekyll                      serve files as-is, skip Jekyll
```

Each page is self-contained: its CSS is inlined in a `<style>` block in the head, so a page
is one request and works from `file://` as well as over HTTP. The three copies of that block
are identical — change one, change all three.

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

- `https://michaelvd2.github.io/ultrawide/privacy/`
- `https://michaelvd2.github.io/ultrawide/support/`

Those are the two URLs App Store Connect asks for (Privacy Policy URL, Support URL).

Issues must stay enabled: both pages route "Report a problem" to
`https://github.com/michaelvd2/michaelvd2.github.io/issues/new`.

## Conventions worth keeping

- **App name appears once per page**, in the `<title>` and in the `<span class="app">` inside
  the `<h1>`. A rename is a two-line edit per page. The folder name `/ultrawide/` is separate
  from the display name and can stay as it is.
- **A support email** can be added later: each page carries a single-line
  `<!-- SUPPORT_EMAIL: ... -->` comment at the "Report a problem" section marking the spot.
- **Adding an app**: copy `ultrawide/` to a new folder, edit the two names per page, and add
  one `<section>` to `index.html`.
- Nothing on these pages is tracked, so nothing needs a cookie banner. Keep it that way.
