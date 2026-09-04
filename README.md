# TrendSetter — Privacy Policy Site

Static site hosted on GitHub Pages.

**Live URL:** https://scottvelivis.github.io/TrendSetterPrivacyPolicy/

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Landing page |
| `.nojekyll` | Serve files as-is (no Jekyll processing) |
| `.github/workflows/pages.yml` | Builds and deploys the site on every push to `main` |

## One-time setup

In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Custom domain (optional)

Add a `CNAME` file at the repo root containing the domain, then point a DNS
`CNAME` record at `scottvelivis.github.io`.
