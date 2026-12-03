# ocean

Haiyang Huang's academic homepage, using the same Jekyll project structure as the Wu Lin homepage.

Website: https://wulin0919.github.io/ocean/

## Content

- `_data/profile.yml`: personal profile, supervisors, education, email and portrait.
- `_data/authors.yml`: bold author names.
- `_data/display.yml`: homepage module visibility and publication count.
- `_data/navigation.yml`: navigation links.
- `_news/`: the 12 full publication citations displayed on the homepage.
- `_publications/`: publication metadata and DOI links.
- `_includes/`, `_layouts/`: reusable page templates.
- `assets/`: stylesheets, scripts, portrait and university badge.
- `_config.yml`: website title and the `/ocean` project path.
- `Gemfile`: Jekyll dependencies.

The empty `_posts/` and `_showcase/` folders retain the original template structure without sample content.

## Local preview

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Visit http://127.0.0.1:4000/ocean/ .

## Publishing

This is an independent repository named `ocean`. Publish or push this entire repository to GitHub. In Settings → Pages, use the same branch publishing setup as the original homepage: `main` and `/(root)`.

Jekyll must process the templates, so the repository does not contain a `.nojekyll` file. Generated `_site/` files are ignored. Keep the configured base path `/ocean` for https://wulin0919.github.io/ocean/ .

The published source lives entirely in this repository; it does not depend on the earlier huanghy working folder. Page text, all 12 citations, supervisor order and the two-column education layout are retained.
