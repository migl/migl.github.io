# Miguel Renom

Jekyll website for GitHub Pages.

## Local preview

```bash
bundle exec jekyll serve
```

## Docker

Build the image:

```bash
docker build -t migl-jekyll-site .
```

Run the site locally:

```bash
docker run --rm -p 4000:4000 -p 35729:35729 -v "$PWD":/site migl-jekyll-site
```

Then open `http://127.0.0.1:4000/`.

## GitHub Pages

This repo is configured for a user site at `https://migl.github.io/`.

Expected repository name:

```text
migl.github.io
```
