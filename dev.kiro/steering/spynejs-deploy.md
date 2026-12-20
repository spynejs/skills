---
inclusion: auto
name: spynejs-deploy
description: "Builds a SpyneJS application for deployment and states the serving rules a host must follow. Use when the user asks to deploy, host or publish a SpyneJS application, or to make its pages readable without JavaScript."
---

<!-- Generated from topics/spynejs-deploy.md by scripts/build.mjs. Edit the topic. -->

# Deploy a SpyneJS application

A SpyneJS application is a single-page application. `npm run build` writes it into `dist/` with one `index.html` that draws every page in the browser. `npm run build:static` writes the same application and, beside it, one HTML file for each page with that page's own title, description and text, a Markdown file per page, `llms.txt`, `llms-full.txt`, `sitemap.xml` and `robots.txt`. Deploy the output of `build:static`.

The project's `HOSTING.md` and the "Deploying" section of its `AGENTS.md` are the full text. Read them first.

## Build

1. Set the site's public address in `src/static/data/app.model.json`: `"site": { "url": "https://example.com", "image": "/assets/static/imgs/og-placeholder.png" }`. `site.url` is required and the build stops without it. `site.image` is the picture a shared link shows.
2. Run `npm run build:static`.
3. Read the report it prints, saved as `static-report.json` at the project's root: each route, what was written, and what could not be, with the reason.
   - If every route is complete, deploy `dist/`.
   - If routes are incomplete, tell the user which and why, as the report says it, and ask once whether to run `npm run build:static:full`. It needs `playwright-core`: the command is `npm install --no-save playwright-core`. Never install it or run the full build without a yes.
4. Run `npm run build:static` again whenever the content changes. The pages' files are written at build time.

With the SpyneJS MCP server connected, `run_checks` with the `static` check runs the static build and returns the routes it could not complete.

## Serving rules

The host must apply three rules, in this order:

1. **Static assets.** A request to `/assets/*`, or to any path with a file extension, returns that file and is not rewritten. This covers `/sitemap.xml`, `/robots.txt`, `/llms.txt`, `/llms-full.txt` and each page's Markdown, such as `/about.md`.
2. **A page's own file.** A request for an application route returns that page's file when the static build has written one: `/about` returns `/about/index.html`.
3. **Every other application route** returns `/index.html`, with status 404 where the host can set it.

Addresses have no closing slash. Do not redirect `/about` to `/about/`.

No server-side code is required.

## A prompt for a hosting tool

`HOSTING.md` has a prompt that states these rules for a hosting tool or a DevOps team. Give it as written.
