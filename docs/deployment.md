# GitHub Pages Deployment

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** if a source selection is shown.
3. The workflow at `.github/workflows/pages.yml` runs on pushes to `main`.
4. Open the **Actions** tab and wait for **Deploy Laser Lock to GitHub Pages** to finish successfully.
5. The published address is normally `https://yuva52162-cloud.github.io/Laser-Lock/`.

If the workflow cannot deploy, check that GitHub Pages is enabled for the repository and that Actions are allowed to use the Pages deployment environment.