# Manual Vercel deployment

This project is a dependency-free static site. The repository root already contains `index.html`, the `assets/` directory, `personal-lookbook.pdf`, and `vercel.json`; no framework build is required.

## Option 1: Vercel Dashboard

1. Sign in at [vercel.com](https://vercel.com/) and choose **Add New → Project**.
2. Import the GitHub repository [`dhirajhostel56-dev/style-archive-portfolio`](https://github.com/dhirajhostel56-dev/style-archive-portfolio).
3. Keep the root directory as the repository root.
4. Choose **Other** as the framework preset if Vercel asks for one.
5. Leave the Build Command, Install Command, and Output Directory empty. Vercel will serve the root `index.html` directly.
6. Click **Deploy**.

The `vercel.json` file adds clean URLs, immutable caching for the lookbook images, and download behavior for the PDF.

## Option 2: Vercel CLI

From the repository root:

```bash
npm install --global vercel
vercel login
vercel --prod
```

When prompted, use the current directory as the project root and keep the default static settings. The CLI will print the production URL when deployment completes.

## Updating the site

After the first Dashboard import, future pushes to `main` deploy automatically. With the CLI, run `vercel --prod` again after making changes.
