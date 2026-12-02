# Ye Jin Kwon: personal academic website

A static, single-page site (HTML + CSS, with a little optional JavaScript). It has no build step and no dependencies.

```
index.html              all page content
css/style.css           styles (white + sky blue, responsive, print)
js/main.js              mobile menu, active-section highlighting (optional)
assets/ye-jin-kwon.jpg  headshot
assets/Ye-Jin-Kwon-CV.pdf
assets/favicon.svg      tab icon ("Jin" in Fraunces italic); favicon.ico + apple-touch-icon.png are fallbacks
```

## Preview locally

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish (GitHub Pages)

`.github/workflows/deploy-pages.yml` publishes the site on every push to `main`. It can also be run by hand from the *Actions* tab. It uploads only `index.html`, `css/`, `js/` and `assets/`.

One-time setup:

1. Push this folder to a GitHub repository with `main` as the default branch.
2. In the repository, go to *Settings → Pages → Build and deployment* and set **Source** to **GitHub Actions**.
3. On the same page, enter the domain under **Custom domain** and save. With Actions-based publishing the domain is stored in this setting; a `CNAME` file in the repository is not used.
4. At your domain registrar, add the DNS records:
   - **Apex domain** (e.g. `example.com`): four `A` records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`. Optionally add the matching `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153` and `2606:50c0:8003::153`. Also add a `www` `CNAME` record pointing to `<github-username>.github.io`.
   - **Subdomain** (e.g. `www.example.com` or `jin.example.com`): one `CNAME` record pointing to `<github-username>.github.io`.
5. Once the DNS check passes (this can take up to a day), tick **Enforce HTTPS**.
6. Recommended: verify the domain under your GitHub account's *Settings → Pages*, so no other repository can claim it.

After the site has a domain, add an `og:image` tag in `<head>` that uses the absolute URL of the headshot, so link previews show the photo. There is a commented placeholder for it.

## Updating content

- **CV**: replace `assets/Ye-Jin-Kwon-CV.pdf`, keeping the same filename.
- **Publications / presentations / teaching**: each section in `index.html` is a plain list. Copy an existing `<li>` and edit it.
- **Photo**: replace `assets/ye-jin-kwon.jpg`. A square image of at least 400×400 works best.

## Sources

The content comes from the UConn Political Science profile
(https://polisci.uconn.edu/person/ye-jin-kwon/) and the CV dated 2026-05-04.

The two DOIs are **swapped** in that CV. The site uses the correct ones, checked against Crossref:

- *Korean Journal of Area Studies* 41(1): `10.29159/KJAS.41.1.5`
- *Discourse 201* 24(3): `10.17789/discou.2021.24.3.003`
