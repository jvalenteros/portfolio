# Micah Truelove-Herrick — Portfolio

Personal journalism portfolio. Static site built with [Astro](https://astro.build),
hosted on GitHub Pages at <https://micahth04.github.io/portfolio/>.

## Development

```sh
npm install
npm run dev       # localhost:4321
npm run build     # outputs to dist/
npm run preview   # serve the production build
```

Open `/portfolio/` on the local development or preview server.

## Deployment

In the repository's **Settings → Pages → Build and deployment**, set **Source**
to **GitHub Actions**. The workflow in `.github/workflows/deploy.yml` installs
the locked dependencies, builds with Astro, and deploys `dist/` on pushes to
`main`. It can also be run manually from the Actions tab. CI uses Node.js 24.

The default Jekyll workflow cannot build Astro source files: Astro's `---`
blocks contain JavaScript, not YAML. Publish the Astro build output using the
included workflow.

The GitHub Pages URL and `/portfolio/` base path are configured in
`astro.config.mjs`. Public asset links use `import.meta.env.BASE_URL` so they
include that base path. For a custom domain, update `site` and set `base` to `/`.

## Articles

Each article is a markdown file in `src/content/articles/` containing
frontmatter only. Articles link out to the original publication; full text
is never hosted.

```md
---
headline: Article headline
url: https://example.com/original-article
outlet: The Arrow
date: 2026-09-01
excerpt: >-
  Two to three sentences summarizing the piece.
featured: false
---
```

| Field        | Required | Notes                                              |
| :----------- | :------- | :------------------------------------------------- |
| `headline`   | yes      |                                                    |
| `url`        | yes      | Link to the original article                       |
| `outlet`     | yes      | Publication name                                   |
| `date`       | yes      | `YYYY-MM-DD`                                       |
| `excerpt`    | yes      | Two to three sentences                             |
| `featured`   | no       | Shown under "Selected work"; newest three only     |
| `draft`      | no       | Hidden from the site without deleting the file     |
| `archiveUrl` | no       | Wayback Machine link                               |

Non-featured articles appear in the archive, grouped by year. The schema is
defined in `src/content.config.ts`.

## Site copy

Name, tagline, bio, and contact links are in `src/site.config.ts`.

## Structure

```text
public/
  resume.pdf            served at /resume.pdf
reference/              design mockup
src/
  components/           page sections
  content/articles/     one file per article
  content.config.ts     article schema
  layouts/Layout.astro  document head, fonts, structured data
  pages/index.astro     homepage
  site.config.ts        site copy
  styles/global.css     global styles
```
