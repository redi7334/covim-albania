# Covim Tirana: website

**Live site: [covimalbania.com](https://covimalbania.com/en/)** · [Shqip](#shqip)

The website of the official Covim Caffè distributor in Tirana: a product catalog, product pages, a free-machine offer for businesses, and contact, in **Albanian, Italian and English**. There is no online checkout; customers call or write on WhatsApp.

It is a static site built with plain HTML, CSS and JavaScript. A small Node.js script generates every page from product data and translation files, with no npm dependencies.

## Features

- **Catalog** of 44 products with search, filters (category, capsule system, blend) and sorting by intensity. The filters are kept in the URL, so a filtered view can be shared.
- **Three languages**, 147 generated pages, each linked to its version in the other two languages.
- **WhatsApp contact**: product buttons and the contact form open a chat with the message already written.
- **SEO**: sitemap, canonical and `hreflang` links, generated at build time.
- **Link check**: every deploy checks all internal links and images, and stops if one is broken.
- **Mobile layout**, and animations that respect the reduced-motion setting.

## Run it locally

You need Node.js 20+ (and Python 3 for the local server).

```bash
npm run dev      # build and serve at http://localhost:8080
npm run build    # build into dist/
npm run check    # check internal links and images (after a build)
```

## Project structure

| Path | What it holds |
|---|---|
| `build.mjs` | Generates the pages, sitemap and robots.txt |
| `check-links.mjs` | Checks internal links and images |
| `src/products.mjs` | Product data |
| `src/i18n.mjs` | Texts and routes in the three languages |
| `src/pages.mjs`, `src/lib.mjs` | Page templates and shared components |
| `src/config.mjs` | Phone, WhatsApp, Instagram, address, opening hours |
| `assets/` | CSS, browser JavaScript and images |

The site is hosted on Netlify, which builds and publishes every push to `main`.

Product photos and the logo are official Covim material (covimcaffe.it), used with Covim's permission for the Tirana distributor. Other brand names belong to their owners.

---

<a id="shqip"></a>

# Covim Tiranë: website

Faqja e distributorit zyrtar të Covim Caffè në Tiranë. Katalog, detaje produktesh, pajisje falas për biznese dhe kontakt, në **shqip, italisht dhe anglisht**. Pa porosi online: klientët telefonojnë ose shkruajnë në WhatsApp.

Faqe statike, pa varësi (vetëm Node.js 20+). Gjenerohen 147 faqe nga të dhënat dhe përkthimet.

## Komandat

```bash
npm run dev      # ndërton dhe e hap në http://localhost:8080
npm run build    # ndërton në dist/
npm run check    # kontrollon lidhjet dhe fotot e brendshme
```

## Ku ndryshohen gjërat

| Çfarë | Ku |
|---|---|
| Telefoni, WhatsApp, Instagram, email, adresa, orari | `src/config.mjs` (fushat bosh fshihen vetë) |
| Tekstet në 3 gjuhë | `src/i18n.mjs` |
| Produktet (shto, fshi, intensitet, paketim) | `src/products.mjs` (`off: true` e fsheh një produkt) |
| Dizajni (ngjyra, fonte) | `assets/css/styles.css` (variablat në krye) |
| Ilustrimet (filxhani, makinat) | `src/art.mjs` |
| Fotot e produkteve | `assets/img/products/<id>.webp` |

Pas çdo ndryshimi bëj `git commit` dhe `git push`: GitHub ndërton dhe publikon automatikisht.

## Deploy (Netlify)

`netlify.toml` e ka gati: komanda `node build.mjs && node check-links.mjs`, publikim nga `dist/`, header-a sigurie dhe cache.

1. Netlify > *Add new site* > *Import from Git* > zgjidh repo-n `covim-albania`.
2. Settings i merr vetë nga `netlify.toml`. Çdo `git push` te `main` publikon automatikisht.
3. **Domain i vet:** Domain management > *Add a domain*. Pastaj te Site configuration > Environment variables shto `SITE_URL=https://domaini-yt.al` dhe bëj *Trigger deploy*, që sitemap, canonical dhe hreflang të marrin adresën e re.

## Materiale

Fotot e produkteve dhe logoja janë materiale zyrtare të Covim (covimcaffe.it), përdorur me lejen e Covim për distributorin në Tiranë. Markat Nespresso®, Dolce Gusto®, A Modo Mio®, Espresso Point®, Firma® dhe Lavazza Blue® janë të pronarëve përkatës (shënim në footer).
