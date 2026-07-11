# Second Chapter Technologies — Company Website

Static one-page site for GitHub Pages, custom domain: secondchaptertechnologies.com

## Files
- index.html — the site (self-contained, no build step)
- assets/ — logo + favicons
- CNAME — tells GitHub Pages which domain to serve (secondchaptertechnologies.com)

## Deploy (GitHub Pages)
1. Create a PUBLIC repo (e.g. `2ct-website`) and upload all files (keep the folder structure: index.html at root, assets/ folder, CNAME at root).
2. Repo → Settings → Pages → Source: "Deploy from a branch" → Branch: main / (root) → Save.
3. Under Settings → Pages → Custom domain, it should auto-populate from the CNAME file. Leave "Enforce HTTPS" checked once available.

## DNS (at GoDaddy — apex + www)
Apex A records (point secondchaptertechnologies.com at GitHub Pages):
  A  @  185.199.108.153
  A  @  185.199.109.153
  A  @  185.199.110.153
  A  @  185.199.111.153
www CNAME:
  CNAME  www  <your-github-username>.github.io

Remove any existing GoDaddy "parked"/forwarding A records first so the stub stops serving.
DNS can take minutes to a few hours. GitHub then issues an HTTPS cert automatically.
