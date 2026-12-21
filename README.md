# garyrafferty.com

The Jekyll site that serves [garyrafferty.com](https://garyrafferty.com), hosted on GitHub Pages.

## Local development

Install the Ruby version specified in `.ruby-version` (for example with rbenv or asdf), then install the dependencies and start Jekyll:

```bash
bundle install
bundle exec jekyll serve --safe --baseurl ''
```

Open http://localhost:4000 to preview the site.

To build the site locally using the same safe-mode setting as GitHub Pages:

```bash
JEKYLL_ENV=production bundle exec jekyll build --safe --baseurl ''
```

The generated site is written to `_site/`.

## Dependencies and checks

The Gemfile pins the GitHub Pages dependency set, and `_config.yml` pins the Minimal Mistakes remote theme. Commit changes to `Gemfile.lock` whenever dependencies are intentionally updated.

The **Jekyll build** workflow validates pull requests and uploads the generated site and dependency lockfile as artifacts for review. It does not publish the site. Download the `jekyll-site` artifact, extract it, and serve the extracted directory containing `index.html` with `python3 -m http.server 8000` for a local preview.

When updating the theme, preview the home page, about page, archives and representative posts. Check navigation, images, code blocks, sitemap and existing permalinks before merging.

Ruby 3.3 is in security maintenance; revisit the Ruby version as the GitHub Pages dependencies permit.
