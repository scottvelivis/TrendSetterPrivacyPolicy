# TrendSetter — Privacy Policy Site

A plain static site on GitHub Pages that hosts the privacy policy for the
TrendSetter app. No build step, no framework, no dependencies — just HTML and
CSS, deployed by a GitHub Actions workflow on every push to `main`.

**Live:** https://scottvelivis.github.io/TrendSetterPrivacyPolicy/

---

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | **The privacy policy.** Self-contained: styles are inline in a `<style>` block. |
| `.nojekyll` | Tells Pages to serve files verbatim instead of running them through Jekyll. |
| `.github/workflows/pages.yml` | Uploads the repo root and deploys it to Pages. |
| `.gitignore` | `.DS_Store` |
| `CNAME` | Not present yet — only needed for a custom domain (see below). |

---

## How deployment works

```
push to main  →  workflow runs  →  artifact uploaded  →  Pages deploys  →  live
```

`.github/workflows/pages.yml` does four things:

1. `actions/checkout` — clones the repo
2. `actions/configure-pages` — reads the repo's Pages settings
3. `actions/upload-pages-artifact` with `path: .` — packages the **entire repo root**
4. `actions/deploy-pages` — publishes that package

Because step 3 uploads the whole root, every file you commit is published,
including `README.md`. That's fine for a public repo, but don't put anything
private here.

Typical run time is 10–20 seconds. Watch it from the CLI:

```sh
gh run list --limit 5
gh run watch <run-id> --exit-status
```

Or in the browser under the repo's **Actions** tab.

### Required permissions

The workflow needs these, already declared at the top of the file. Removing any
one of them breaks the deploy:

```yaml
permissions:
  contents: read   # checkout
  pages: write     # publish
  id-token: write  # OIDC token deploy-pages uses to authenticate
```

---

## Initial setup (already done — recorded for reference)

Recreating this from scratch on a new repo:

1. Add `index.html`, `.nojekyll`, and `.github/workflows/pages.yml`.
2. Commit and push to `main`.
3. Enable Pages with the Actions source. In the UI:
   **Settings → Pages → Build and deployment → Source: GitHub Actions**.
   Or from the CLI:

   ```sh
   gh api -X POST repos/<owner>/<repo>/pages -f build_type=workflow
   ```

4. If the first push happened before Pages was enabled, re-run the workflow —
   `gh workflow run "Deploy to GitHub Pages"` — or push any commit.

The repo must be **public** for Pages on the free plan. Private repos need
GitHub Pro or an organization plan.

---

## Making changes

Edit the HTML, commit, push. That's the whole loop.

```sh
# preview locally first
python3 -m http.server 8000
# → http://localhost:8000

git add -A
git commit -m "Update privacy policy"
git push
```

The live site updates within roughly a minute of the push. If you don't see the
change, hard-reload (`Cmd+Shift+R`) — Pages sets a 10-minute browser cache on
HTML.

### The privacy policy

The policy **is** `index.html`, so the URL to file in App Store Connect is the
bare site URL:

```
https://scottvelivis.github.io/TrendSetterPrivacyPolicy/
```

Keep that URL stable once submitted — the stores re-check it, and a 404 can
hold up a review.

The policy's factual claims were checked against the app source, not written
from memory. If any of these change in TrendSetter, the policy has to change
with them:

| If the app... | Then update |
| --- | --- |
| requests HealthKit **write** access (`toShare:` stops being empty) | "read-only" claims throughout |
| reads new HealthKit types | the enumerated list under "What TrendSetter reads" |
| adds analytics, crash reporting, or any third-party SDK | "What TrendSetter does not do" |
| makes network requests, or adds a server or account | "Where your data is stored" |
| adds iCloud/CloudKit sync | "Where your data is stored" |
| adds export or share | a new section on data leaving the device |

Bump the "Last updated" date whenever the text changes materially.

---

## Custom domain (optional)

Free, HTTPS included via an auto-provisioned Let's Encrypt certificate. You pay
only the registrar for the domain (~$10–15/yr for a `.com`).

Not required: Apple and Google both accept a `github.io` URL as a privacy
policy link.

### DNS

*Subdomain* — `privacy.yourdomain.com`. Preferred if you already own a domain:

| Type | Name | Value |
| --- | --- | --- |
| CNAME | `privacy` | `scottvelivis.github.io` |

*Apex* — `yourdomain.com`:

| Type | Name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

Confirm these against
[GitHub's docs](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site)
before relying on them — the IPs change rarely, but they do change.

### Repo side

Both steps, not one:

1. Commit a `CNAME` file at the repo root containing only the domain, no scheme
   and no trailing slash:

   ```
   privacy.yourdomain.com
   ```

2. Set the same domain in **Settings → Pages → Custom domain**, or:

   ```sh
   gh api -X PUT repos/<owner>/<repo>/pages -f cname=privacy.yourdomain.com
   ```

The settings entry is what routes traffic; the committed `CNAME` file keeps an
Actions deploy from clearing it. Once DNS resolves and the certificate issues —
minutes, occasionally up to a day — tick **Enforce HTTPS**.

### Gotchas

- **Cloudflare:** set the record to DNS-only (grey cloud). Proxying (orange
  cloud) blocks GitHub's certificate validation. If you want the proxy on,
  enable it after the cert issues and set SSL mode to Full (strict).
- **Apex + www:** configure both; GitHub redirects between them automatically.
- Changing the domain re-triggers certificate provisioning, and the site serves
  HTTP-only until that finishes.

---

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| Workflow fails at `deploy-pages` | Pages isn't enabled, or the source isn't set to GitHub Actions. See setup above. |
| 404 on the live URL | First deploy hasn't finished, or the file isn't named `index.html`. Check the Actions tab. |
| Change not visible | Pages' 10-minute HTML cache. Hard-reload, or wait it out. |
| Custom domain shows a cert warning | Certificate still provisioning. Wait, then enable **Enforce HTTPS**. |
| `Node.js 20 is deprecated` warning | Cosmetic. The pinned actions target Node 20 and the runner forces Node 24. Clears when the actions ship new majors. |
| Workflow push rejected over HTTPS | The token lacks the `workflow` scope. Push over SSH, or `gh auth refresh -s workflow`. |

---

## Reference

- [GitHub Pages docs](https://docs.github.com/pages)
- [Custom domains](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site)
- [`actions/deploy-pages`](https://github.com/actions/deploy-pages)
