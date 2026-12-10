# Main site

Home page, built with Jekyll and [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/).
The blog at `/strassen-spectrum/` lives in its own `strassen-spectrum` repository.

## Publish

1. Push to the root of a repository named `<username>.github.io`.
2. Settings > Pages > "Deploy from a branch", then `main` and `/ (root)`.

## Edit

- Title: `title` in `_config.yml`
- Header image: replace `assets/images/header.jpg`

## Preview locally

    bundle install
    bundle exec jekyll serve

Then open <http://localhost:4000>. The blog link only works once published.
