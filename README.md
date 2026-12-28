# sidussoftware.ch

The Sidus Software website: one page in English (`index.html`) and Italian (`it/index.html`), in plain HTML and CSS.

Run `python3 -m http.server` and open <http://localhost:8000>.

- Change texts in both languages: `index.html` and `it/index.html`.
- On wide screens the products are placed by hand: if you move one, or add one, update both `style.css` and
  `constellation.svg`.
- GitHub Pages publishes every push to `main`, for now at <https://sidussoftware.github.io/sidussoftware.ch/>. Once the
  domain is registered, set `sidussoftware.ch` as the custom domain in the Pages settings.

The [Jost](https://github.com/indestructible-type/Jost) font in `fonts/` is under the SIL Open Font License 1.1
(`fonts/OFL.txt`).
