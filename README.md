# Shakh website

A static HTML, CSS, and JavaScript storefront. GitHub Actions deploys the files at the repository root to GitHub Pages whenever `main` is updated.

## Publish

1. Create a GitHub repository named `shakh-site` and add these files.
2. Open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
3. Push the `main` branch. The workflow in `.github/workflows/deploy.yml` publishes the site.
4. Check **Actions** for the deployment result and open the Pages URL shown there.

The custom domain is not configured here. Confirm whether `shakh.shop` should replace the current storefront before changing its DNS.

