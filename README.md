# explore

Standalone, self-contained HTML explainers on assorted technical topics, served as a static site via GitHub Pages.

## Live site

Once Pages is enabled: `https://the-mechanlc.github.io/explore/`

## Layout

```
index.html            landing page — links to every explainer
explainers/           one self-contained .html per topic
```

## Adding an explainer

1. Drop the `.html` file into `explainers/`.
2. Add a `<a class="card">` entry in `index.html`.

## Enabling GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → branch `main`, folder `/ (root)`.
