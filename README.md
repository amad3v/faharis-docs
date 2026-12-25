# Faharis docs

The guide to [Faharis](https://github.com/amad3v/faharis), an independent MyAnimeList app for Android. It's a static
site, built with [Astro](https://astro.build) and [SolidJS](https://www.solidjs.com) and served at
<https://amad3v.github.io/faharis/>.

## Working on it

```sh
pnpm install
pnpm dev        # http://localhost:4321/faharis/, with live reload
pnpm check      # type-check
pnpm build      # the site, in dist/
pnpm preview    # serve dist/ as it will be served
```

## Where things are

| Path                      | What                                                      |
| ------------------------- | --------------------------------------------------------- |
| `src/pages/`              | The guide, one page for each section of the app           |
| `src/lib/site.ts`         | Project links, the signing certificate and the navigation |
| `src/assets/screenshots/` | The app's screenshots, in light and dark                  |
| `public/google*.html`     | Proves the site's owner to Google Search Console: keep it |

## Deploying

This repository holds the source; GitHub Pages serves the site from
[`amad3v/amad3v.github.io`](https://github.com/amad3v/amad3v.github.io), which only receives built files.
`.github/workflows/site.yml` checks and builds the site for every push and pull request, and from `main` replaces that
repository's `faharis/` folder with the result.

It pushes with a deploy key that can write to the publishing repository and nothing else: the secret
`PAGES_DEPLOY_KEY` of the `pages` environment.

## License

GPL, version 3 or later: see [LICENSE](LICENSE).
