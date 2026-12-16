# Jonathan C. Teixeira — Academic Homepage

Source repository for my academic homepage built with [Quarto](https://quarto.org/) and deployed automatically via GitHub Actions to **GitHub Pages**:

🌐 **https://johnteixeira-ctec-ufal.github.io**

## Local Development

```powershell
# Live preview
quarto preview

# Build static site into _site/
quarto render
```

## Deployment (GitHub Pages)

Every push to `main` triggers `.github/workflows/publish.yml`, which renders the Quarto website and publishes `_site/` directly to GitHub Pages (ensure **Settings → Pages → Build and deployment → Source** is set to **GitHub Actions**).
