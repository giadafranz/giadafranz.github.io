# giadafranz.github.io

Source of my personal website, [giadafranz.github.io](https://giadafranz.github.io).

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT license, see `LICENSE`).

## Where things are

| What                    | File                                                   |
| ----------------------- | ------------------------------------------------------ |
| Home page               | `_pages/about.md` (photo: `assets/img/prof_pic.jpg`)   |
| Publications            | `_bibliography/papers.bib`                             |
| Teaching                | `_pages/teaching.md`                                   |
| Minimal surfaces course | `_pages/minimal_surfaces.md` (PDFs in `assets/pdf/`)   |
| Reading seminar         | `_pages/reading_seminar.md`                            |
| News                    | `_news/` (example announcements in `_news_templates/`) |
| Site settings           | `_config.yml`                                          |

## Publishing

Every push to `main` runs the **Deploy site** workflow (`.github/workflows/deploy.yml`), which builds the site and publishes it to the `gh-pages` branch. Changes are usually live a few minutes after a push. Deploys run one at a time, so the newest commit is always the one that ends up online.
