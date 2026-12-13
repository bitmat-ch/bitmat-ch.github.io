# bitmat.ch

The landing page for [Bitmat](https://bitmat.ch), served by GitHub Pages.

- **Markup and styles:** `_layouts/home.html` (one layout for every language).
- **Texts:** `_data/i18n/en.yml`, `de.yml`, `fr.yml`, `es.yml`. Every file needs the same keys.
- **Pages:** `index.html` (English) and `de/`, `fr/`, `es/`. Each is only front matter that picks the language.

## Adding a language

1. Copy `_data/i18n/en.yml` to `_data/i18n/<code>.yml` and translate the values. Set `home` to `/<code>/`.
2. Create `<code>/index.html` with front matter `layout: home` and `lang: <code>`.
3. In `_layouts/home.html`, add the language to the `hreflang` links in the head, the language switcher in the nav, and the CSS rule that highlights the current language.
