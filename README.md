[![Version](https://img.shields.io/jetbrains/plugin/v/net.aivory.helper.astro)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.astro) [![Downloads](https://img.shields.io/jetbrains/plugin/d/net.aivory.helper.astro)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.astro) [![Rating](https://img.shields.io/jetbrains/plugin/r/stars/net.aivory.helper.astro)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.astro)

# Helper for Astro

Pay once, no subscription: deploy setup, image tools, and front matter forms for your Astro site. Also one-click integration install, quality checks, and live preview.

![Helper for Astro](docs/images/01-overview.png)

Helper for Astro has no subscription. It works offline. The addon list falls back to a built-in list, and addon install needs Node.js and npm.

This repository takes issues only. It holds no source code. The plugin is a paid plugin from [AIVory](https://aivory.net).

## Install

1. Open **Settings > Plugins > Marketplace** in your IDE.
2. Search for **Helper for Astro**.
3. Click **Install**, then restart the IDE.

You can also install it from the [Marketplace page](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.astro).

Open a project that has a Astro site, then open the tool windows **Astro Navigator** (left), **Astro Workspace** (bottom), and **Astro Content** (right). A welcome balloon shows at the first start. Reopen it from **Help > Helper for Astro: Welcome**. The tour is in **Help > Helper for Astro: Tour**.

## What it does

The Helper adds three tool windows and a Preview tab in the editor.

| Window | Tab | What you do there |
|---|---|---|
| Astro Navigator (left) | Content tree | Browse the collections in `src/content`, the pages, layouts, and components |
| Astro Workspace (bottom) | Media | Search the media files, copy a path or a Markdown image link, delete files |
| Astro Workspace (bottom) | Addons | Search, one-click install, and uninstall packages: themes, integrations, and starters |
| Astro Workspace (bottom) | Quality | Run a quality audit with scores for SEO, accessibility, and performance |
| Astro Workspace (bottom) | Deploy | Add a deploy target and write its config file (Netlify, Vercel, Cloudflare Pages, Firebase Hosting, GitHub Actions, GitLab CI, Bitbucket Pipelines, CircleCI, SSH and rsync, AWS S3) |
| Astro Workspace (bottom) | Images | Set resize, quality, WebP, and responsive sizes. Open the image editor from Media (crop, rotate, flip, resize) |
| Astro Content (right) | Content | Create a post, a collection item, a page, or an MDX page from a layout |
| Astro Content (right) | Page Layout | Build a page layout |
| Astro Content (right) | Front Matter | Edit the front matter of the open file in a form (YAML, TOML, JSON) |
| Editor | Preview | Open a content file in the Preview tab of the editor, with the Astro dev server started for you |

The plugin also adds a Astro Dev run configuration, a file type for `astro.config.mjs`, `astro.config.ts`, and `astro.config.js`, and these entries in the Tools menu: New Content, Refresh Content, Build Site, Start Dev Server, Stop Dev Server, and Addon Manager.

## Screenshots

**Edit front matter as a form**

![Edit front matter as a form](docs/images/02-front-matter.png)

**Optimize, generate sizes, convert to WebP**

![Optimize, generate sizes, convert to WebP](docs/images/06-images.png)

**Preview your site inside the IDE**

![Preview your site inside the IDE](docs/images/09-preview.png)

**Audit speed, SEO and accessibility**

![Audit speed, SEO and accessibility](docs/images/07-quality.png)

**Sketch a page, copy the ASCII wireframe**

![Sketch a page, copy the ASCII wireframe](docs/images/03-page-layout.png)

**Install and remove Astro integrations**

![Install and remove Astro integrations](docs/images/04-addons.png)

**Deploy to Netlify, Vercel or GitHub Actions**

![Deploy to Netlify, Vercel or GitHub Actions](docs/images/05-deploy.png)

## Price

- \$14.90 for an individual license, \$19.90 for an organization license
- One-time purchase, no subscription
- 50% off for universities and educational organizations, startups, and non-profits
- 40% off for former student license holders

## Feedback

We are a young plugin. Bug reports and ideas are welcome.

- Open an [issue](https://github.com/aivorynet/helper-for-astro-jetbrains/issues) in this repository.
- Leave a [review](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.astro) on the Marketplace.
- Write to support@aivory.net.

## Documentation

- [Tutorials](https://plugins.jetbrains.com/plugin/37128-helper-for-astro/tutorials) on the Marketplace

## Videos

Videos are not published yet.

## Kronk CMS Manager

Need every static site generator and AI features? See [Kronk CMS Manager](https://plugins.jetbrains.com/plugin/29886-kronk-cms-manager).

## License

The plugin is proprietary. The license terms are shown at purchase on the JetBrains Marketplace.

Helper for Astro is an independent plugin and is not affiliated with Astro Technology Company or JetBrains.
