# exiledata-assets

Static art for [exiledata.com](https://exiledata.com): Path of Exile 2 item, skill and UI art as `.webp`, the
skill tutorial videos as `.webm`, and the passive tree data and sprite sheets. Served from Cloudflare Pages at
`assets.exiledata.com`. The repo holds output only; nothing here is built.

It is one of three working repos under `/c/dev`, with `exiledata-ui` (the site and its `/api` Worker) and
`exiledata-extraction` (the game data and art pipeline). It is also where the workspace's shared docs live:

- [`AGENTS.md`](AGENTS.md): the binding rules for working in any of the three repos.
- [`DEVELOPMENT.md`](DEVELOPMENT.md): local development and Cloudflare deployment for the whole stack.
- [`docs/notes/`](docs/notes/README.md): project notes (backlog, decisions, data quirks, feature history).

## Layout

An image's URL is its game art path plus `.webp`, so the UI derives it from the catalog with no lookup table:

```
https://assets.exiledata.com/<artPath>.webp
e.g.  /2DItems/Currency/CurrencyRerollRare.webp
```

```
2DItems/  2dart/  textures/     game art, mirroring the game's own paths (~14,000 webp, ~100 MB)
art/videos/skilltutorials/      skill tutorial videos (235 webm, ~1 GB)
skilltree/  passives-tree/      passive tree data (json) and sprite sheets
atlas-tree/  genesis-tree/      atlas and Genesis tree sprite sheets
patchnotes/  ui/                images used by patch notes pages; resistance icons
_headers                        CORS for every file; one year immutable cache on *.webp and *.webm
index.html  404.html            landing page and a real 404 (a missing asset must not rewrite)
scripts/                        stage-deploy.mjs, deploy.mjs, vendor-skilltree.mjs
```

Paths are case-sensitive on Cloudflare but not on Windows or the local server, so a path that works locally
can 404 live. Tree sprite sheets carry a content hash in the file name; game art does not.

## How files get here

Extraction runs in `exiledata-extraction/dat-export` and writes straight into this repo. Its three skills
(`.claude/skills/` there) are the procedure: `catalog-extraction` for the data, `asset-extraction` for art,
`skill-video-extraction` for videos. Decoding is pure Node (no ImageMagick). The tree files are copied in by
`scripts/vendor-skilltree.mjs`. A patch commit is the delta: new files, and occasionally an overwritten path.

## Local server

```sh
npm --prefix /c/dev/exiledata-assets start      # wrangler pages dev on http://127.0.0.1:4201, honours _headers
```

The UI's development config reads art from `:4201`, so the passive tree and all images need this running.

## Deploy

```sh
npm --prefix /c/dev/exiledata-assets run deploy # stages dist-deploy/, then uploads it to Cloudflare Pages
```

Credentials come from the gitignored `.env` (see `.env.example`). Staging copies everything except repo
plumbing, docs, dotfiles and the 60 fps video sources, and fails past Cloudflare's limits (20,000 files per
deployment, 25 MB per file). Stop the local server first: it locks the wrangler cache the deploy needs.

Assets normally ship before the UI, and the order inverts when a deploy deletes a file the live site still
names; the rule is in [`AGENTS.md`](AGENTS.md).

> **Cache caveat.** `*.webp` and `*.webm` are `immutable` at stable paths. When a patch overwrites an existing
> path, purge it in the Cloudflare dashboard (the deploy token cannot purge), or the edge and browsers keep
> the old image for up to a year. New paths are unaffected.
