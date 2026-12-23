# AnkiTov Documentation

Source for the AnkiTov documentation site: **https://docs.ankitov.org/**
(served from GitHub Pages via the `CNAME` file; the legacy
`https://yitzhakbg.github.io/ankitov-docs/` URL keeps working until the
custom domain is enabled in repo settings).

- mdBook built from [`docs/src`](./docs/src) and published to GitHub Pages by
  [.github/workflows/docs.yml](.github/workflows/docs.yml) (mdBook 0.5.4).
- This is the **public subset** of AnkiTov's documentation — closed
  architecture chapters are intentionally excluded. Regenerated from the
  AnkiTov sources; the core code lives at
  [AnkiTov](https://github.com/yitzhakbg/AnkiTov).

Build locally: `mdbook build docs` (config in [`docs/book.toml`](docs/book.toml)).