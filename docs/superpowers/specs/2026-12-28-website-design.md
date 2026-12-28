# Sidus Software website: design

Status: approved on 2026-12-28.

## Intent

A showcase site at `sidussoftware.ch` that gets visitors to **use** the software made by Sidus Software. Each
product says what it does, where it runs, and has one button to download or open it.

**Goals:** Pylentra, adiutor-pdf and Versalia on one page, in English and Italian, published with GitHub Pages.

**Non-goals:** finance-tracker (single-user, visitors cannot use it), contact form or email, blog, product
subpages, analytics, automatic language choice.

## Decisions by the owner

- Look: "star chart" (mockup B). *Sidus* is Latin for star: the products are three stars joined in a constellation
  on a dark blue sky map.
- English at `/`, Italian at `/it/`, with a link to switch.
- "Download" opens the latest release on GitHub. "Open" goes to `https://versalia.sidussoftware.ch`, which is not
  online yet.
- The only contact is a link to the GitHub organization.

## Approaches

1. **Plain HTML and CSS (chosen).** One page per language and one stylesheet, nothing to install or build. Text
   changes are made in two files.
2. Template and Node script, as in Versalia. No repeated markup, but a build step for only two pages.
3. Astro. Suits many pages or a blog, and brings dependencies to keep up to date.

## Page

Header (name, language link), headline, three products, footer.

| | English | Italian |
|---|---|---|
| Headline | Free software, ready to use. | Software gratuito, da usare subito. |
| Subtitle | Three open source tools, no account needed. | Tre strumenti open source, senza account da creare. |
| Pylentra | All your SSH connections in one place, with a tabbed terminal and file transfer. | Tutte le tue connessioni SSH in un posto solo, con terminale a schede e trasferimento file. |
| | Linux and Windows | Linux e Windows |
| adiutor-pdf | Merge, reorder and split PDFs. Works offline and never overwrites your original files. | Unisci, riordina e dividi i PDF. Funziona offline e non sovrascrive mai i file originali. |
| | Windows, macOS and Linux | Windows, macOS e Linux |
| Versalia | Turns text into upper case, lower case or title case, following the rules of five languages. | Converte il testo in maiuscolo, minuscolo o titolo, con le regole di cinque lingue. |
| | In the browser | Nel browser |
| Buttons | Download / Open, Code on GitHub | Scarica / Apri, Codice su GitHub |
| Footer | "Sidus" is Latin for star. | In latino "sidus" significa stella. |
| Privacy | No cookies or tracking. GitHub hosts this site and logs visitors' IP addresses. | Nessun cookie né tracciamento. Il sito è ospitato da GitHub, che registra gli indirizzi IP dei visitatori. |

- **Wide screens:** the constellation as in the mockup. No line crosses any text.
- **Phones:** the stars sit on one vertical line on the left, each with its product to the right.
- Star colors come from the products: violet Pylentra, blue adiutor-pdf, red Versalia.

## Files

`index.html`, `it/index.html`, `style.css`, `icon.svg` (a star), `sky.svg`, `constellation.svg`, `fonts/` (Jost and its license), `CNAME`,
`.nojekyll`, `README.md`.

## Calls made by the builder, open to correction

- GitHub Pages serves the root of `main`, with no workflow. This document is therefore reachable on the site too;
  the repository is already public.
- Links between the site's own files are relative, so the site also works on its `github.io` address.
- No JavaScript, no external requests; the font is served by the site.
- The privacy line, because GitHub Pages logs IP addresses. It links to GitHub's privacy statement.
- `hreflang` links and a description on each page for search engines.
- Text contrast at least 4.5:1, visible keyboard focus, drawing hidden from screen readers.
- No automated tests, since there is no logic. Checked with a browser at phone, tablet and desktop widths.

## Left to the owner

- DNS for `sidussoftware.ch`, and turning on Pages in the repository settings.
- Putting Versalia online, or its button leads nowhere.
