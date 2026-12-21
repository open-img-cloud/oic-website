<p align="center">
  <a href="https://openimages.cloud">
    <img src="https://openimages.cloud/img/og.png" alt="openimages.cloud: signed, boot-tested cloud images for OpenStack and Proxmox" width="720">
  </a>
</p>

<h1 align="center">oic-website</h1>

<p align="center">
  <a href="https://github.com/open-img-cloud/oic-website/actions/workflows/ci.yml"><img alt="ci" src="https://github.com/open-img-cloud/oic-website/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/open-img-cloud/oic-website/actions/workflows/deploy.yml"><img alt="deploy" src="https://github.com/open-img-cloud/oic-website/actions/workflows/deploy.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-555"></a>
</p>

<p align="center">
  <a href="https://openimages.cloud"><b>Website</b></a> ·
  <a href="https://openimages.cloud/images/">Catalog</a> ·
  <a href="https://images.openimages.cloud/index.json">index.json</a> ·
  <a href="https://openimages.cloud/docs/">Documentation</a> ·
  <a href="https://github.com/open-img-cloud/oic-website/issues">Report an issue</a>
</p>

Public website for the [Open Images Cloud](https://github.com/open-img-cloud) project: landing page and image catalog, served at <https://openimages.cloud>.

## What

Static site built with [Astro](https://astro.build):

- **Landing**: project pitch, links to the GitHub org and the public image registry.
- **Catalog**: list of published cloud images (Alpaquita, Octavia Amphora, ...) with versions, checksums, signatures and usage examples. Generated at build time from a curated `src/data/images.yaml` enriched with each image's published `MANIFEST.json` (fetched from `https://images.openimages.cloud`).

## Run

Prerequisites:

- Node (pinned in `.nvmrc`), managed via [`fnm`](https://github.com/Schniz/fnm).
- [`pnpm`](https://pnpm.io) (via Corepack: `corepack enable && corepack prepare pnpm@latest --activate`).
- [`direnv`](https://direnv.net) recommended: `.envrc` activates the right Node version automatically.

```bash
direnv allow         # first time only
pnpm install
pnpm dev             # http://localhost:4321
```

## Test

```bash
pnpm check           # astro check (type checking)
pnpm lint            # eslint
pnpm format:check    # prettier
pnpm build           # production build into ./dist
```

## Deploy

The site is deployed to [Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/) (Static Assets, `wrangler.toml`) by the `deploy.yml` workflow: on push to `main`, daily (to refresh the catalog from published `MANIFEST.json` files), and on demand. It needs the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` repository secrets. Pull requests are built by `ci.yml` without deploying.

Upstream lifecycle data (support dates from [endoflife.date](https://endoflife.date), maintained OpenStack series from `openstack/releases`) is read live at build time. `src/data/upstream-snapshot.json` is the fallback when a source is unreachable; `upstream-snapshot.yml` refreshes it every Monday through a PR (`node scripts/refresh-upstream-snapshot.mjs` by hand).

Documentation: both workflows check out the `main` branch of [open-img-cloud/docs](https://github.com/open-img-cloud/docs) into `_docs/` and build it with [Zensical](https://zensical.org/) (pinned, `zensical==0.1.1`) into `dist/docs/`, served at <https://openimages.cloud/docs/>. A docs change is published at the next website deploy (push to `main`, daily run or manual run). Locally, after `pnpm build`:

```bash
git clone https://github.com/open-img-cloud/docs _docs
scripts/build-docs.sh _docs   # uses zensical on PATH, or uvx
```

DNS: apex `openimages.cloud` (and `www` → apex) on the same Cloudflare zone as `images.openimages.cloud`.

## Architecture

```
src/
  data/images.yaml         curated catalog: os, repo, latest/previous versions, variants,
                           status (stable | archive | preview), login user, featured
  lib/images.ts            build-time enrichment: fetches each MANIFEST.json and the file
                           size (HEAD) from images.openimages.cloud; cosign identity constants
  lib/catalog-index.ts     machine-readable exports: index.json (oic-index/v1) and the osism
                           openstack-image-manager definitions
  layouts/Base.astro       HTML shell, theme bootstrap, copy-to-clipboard handler
  pages/
    index.astro            landing: verify terminal, stats, catalog, how it works
    about.astro            why the project exists
    quality.astro          how images are tested (runtime contract)
    sponsors.astro         sponsors
    images/index.astro     catalog with client-side filter
    images/[os].astro      image page: downloads, quick start (OpenStack, Proxmox, verify),
                           provenance panel, previous releases
    verify.astro           step-by-step verification guide
    index.json.ts          /index.json, catalog index for automation (oic-index/v1)
    osism/images.yml.ts    /osism/images.yml, osism openstack-image-manager definitions
  components/              Header, Footer, Logo, ImageRow, StatusBadge, CodeBlock, Terminal, ThemeToggle
  styles/global.css        Tailwind v4 theme, semantic light/dark tokens, self-hosted fonts
public/                    static assets (logos, favicons, og image)
```

The catalog is pure-static: the build reads `src/data/images.yaml`, fetches each image's
`MANIFEST.json` and file size from the published bucket, and renders the pages. A failed fetch
degrades gracefully (the image is listed without enriched metadata), so the site always builds.

Fonts (Inter, JetBrains Mono) are self-hosted through Fontsource: the site makes no third-party
requests.

**Machine-readable catalog.** The build also writes `dist/index.json` (schema `oic-index/v1`:
latest version of every non-preview image with versioned URLs, sha256/sha512, sizes, firmware,
arch and the cosign identity) and `dist/osism/images.yml` (same images for osism
openstack-image-manager, validated against its `etc/schema.yaml`). The `images-router` Worker
relays both as `https://images.openimages.cloud/index.json` and `/osism/images.yml`. Optional
`os_distro`, `os_version` and `glance_properties` fields in `images.yaml` feed them.

**Signature identity.** Keyless signatures carry the identity of the reusable build workflow in
`open-img-cloud/.github`, not of the image repository. The `--certificate-identity-regexp`
shown on the site comes from `CERT_IDENTITY_REGEXP` in `src/lib/images.ts`; keep it in sync
with `IMAGE_STANDARDS.md`, section A.

## Distribution logos

`public/img/logos/` holds the upstream marks, used only to identify each image. They are
trademarks of their respective owners.

| File                                                            | Source                                                                                                                                         |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `alpine-linux.svg`, `oracle.svg`, `openstack.svg`, `fedora.svg` | [Simple Icons](https://simpleicons.org) (CC0 paths), official brand colours                                                                    |
| `nixos.svg`                                                     | [NixOS/nixos-artwork](https://github.com/NixOS/nixos-artwork) `logo/nix-snowflake-colours.svg`                                                 |
| `amazon.svg`                                                    | AWS logo, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Amazon_Web_Services_Logo.svg) (Amazon Linux has no separate public mark) |
| `alpaquita.svg`                                                 | BellSoft Alpaquita mark, redrawn in SVG from the official artwork                                                                              |

Logo tiles stay white in dark mode so every mark keeps its official colours.

## License

[Apache-2.0](LICENSE).

## Share images

Each catalog page has its own Open Graph image, `public/img/og/<os_name>.png`, generated from
`src/data/images.yaml` and the distribution logo:

```sh
node scripts/export-og.mjs   # needs Inter and JetBrains Mono, like scripts/export-brand.mjs
```

Run it when an image is added to the catalog; the images carry no version, so they do not
change with releases. A page without one falls back to `public/img/og.png`.
