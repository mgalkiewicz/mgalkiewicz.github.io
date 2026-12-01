# maciejgalkiewicz.com

Personal blog of Maciej Galkiewicz, built with Jekyll and published with
GitHub Pages. Cloudflare sits in front of the site; its cache is purged
after every deploy by `.github/workflows/purge-cloudflare-cache.yml`.

## Writing locally

Requires Ruby 3.4 (via rbenv).

```bash
bundle install
bundle exec jekyll serve
```

Then open http://127.0.0.1:4000. Google Analytics only loads in
production builds, so local visits aren't counted.

## Theme

Based on [Pixyll](https://github.com/johno/pixyll) by John Otander (MIT,
see `LICENSE.txt`), with local changes: self-hosted fonts, colors as CSS
variables in `_sass/_colors.scss` with automatic dark mode, and inline
SVG icons from [Font Awesome Free](https://fontawesome.com) (CC BY 4.0).
