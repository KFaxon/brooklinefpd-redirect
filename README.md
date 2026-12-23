# brooklinefpd-redirect

Makes links to the Brookline Fire Protection District website work when someone
leaves off the "www".

The website is at <https://www.brooklinefpd.com>. This repository answers for
the bare name, `brooklinefpd.com`, and sends each visitor to the same page on
the real site. `brooklinefpd.com/contact.html` goes to
`www.brooklinefpd.com/contact.html`.

Nothing here is website content. To change the website, edit the website.

## How it works

GitHub Pages serves these files at `brooklinefpd.com`.

| File | What it does |
|---|---|
| `index.html`, `contact.html`, ... | One small redirect for each page of the site. They work with JavaScript off. |
| `404.html` | Everything else: PDFs, photos, and any page added to the website later. Sends the visitor to the same address on `www`. |
| `CNAME` | Tells GitHub Pages which name to answer for. Do not delete it. |
| `.nojekyll` | Serves the files exactly as they are. |

**When a page is added to the website, nothing has to change here.** `404.html`
already covers it.

## Settings it depends on

- **This repository:** Settings, Pages, "Deploy from a branch", `main`, `/ (root)`,
  with "Enforce HTTPS" on.
- **DNS for `brooklinefpd.com`:** four `A` records on the bare name (`@`):
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.

The `www` record and the email records are separate and have nothing to do with
this repository.
