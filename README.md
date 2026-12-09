# lorenzo-dipaola.github.io

Source of the academic website of Lorenzo Di Paola: https://lorenzo-dipaola.github.io/

Built with Jekyll on GitHub Pages, from the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (MIT licence, see `LICENSE`).

## Where things are

- Page content: `_pages/` (one Markdown file per page)
- Menu: `_data/navigation.yml`
- Name, bio and profile links in the sidebar: `_config.yml` (`author:`)
- Images: `images/`
- PDFs and other downloads: `files/` (served at `/files/<name>`)

## Preview locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```
