# Palette Quest link page (ready to deploy, not deployed)

Static link-in-bio and book list for Palette Quest. Built 2026-11-27. Nothing here has been published, and no account or domain has been created or purchased.

A longer recommendation and source list lives in the workspace at `/workspace/marketing/posting/LINK-PAGE-PLAN.md` (not in this repository).

## What’s in this folder

- `index.html` — the page
- `styles.css` — brand colors and type
- `assets/` — logo, covers, favicon (working copies; originals were not changed)
- `fonts/` — subset Fredoka and Nunito (OFL, from the brand folder)
- `.nojekyll` — tells GitHub Pages to serve the files as-is
- `404.html` — a simple branded missing-page screen

All asset paths are relative, so the page works at a project URL such as `https://shanehpittman.github.io/PaletteQuest/` as well as at a custom domain later.

Open `index.html` in a browser to preview it. Do not add tracking scripts or Amazon Associates tags unless Shane approves that sign-up.

## Deploy on GitHub Pages (Shane does this)

GitHub Pages is free for a public repository on GitHub Free. These steps need Shane’s GitHub login (`shanehpittman`). Do not have a bot create the repository or turn Pages on without him.

Official overview: [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

1. On GitHub, sign in as `shanehpittman`.
2. The public repository is already created: [shanehpittman/PaletteQuest](https://github.com/shanehpittman/PaletteQuest). GitHub Free serves Pages only from public repos. Do not put credentials or unpublished book files in this repo.
3. Upload the contents of this folder (not the parent `posting` folder) to the default branch, including `.nojekyll`.
4. Repo **Settings → Pages**. Set the source to the default branch, `/ (root)`.
5. After a few minutes, open the URL GitHub shows, usually `https://shanehpittman.github.io/PaletteQuest/`. Check the logo, both covers, both Amazon buttons, and every social link.
6. Only then add that URL as the website / link-in-bio on each social profile (Instagram’s bio link can only be edited in the mobile app). Do not add a link until the page is actually live.

### Custom domain later (costs money — needs Shane’s approval)

`palettequestco.com` is the planned domain in the brand kit. It had **not** been purchased as of 2026-11-23, and this work did not buy it.

GitHub Pages does not charge for connecting a domain or for the HTTPS certificate. The domain registration itself is a separate yearly fee at a registrar, and Shane has to approve that purchase first. Official DNS steps: [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

Please also read the GitHub Pages terms note in `LINK-PAGE-PLAN.md` before going live.
