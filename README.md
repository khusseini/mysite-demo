# PageKit project

A PageKit app tree: a hub to edit content and a viewer that renders the site, both reading one content repository. PageKit generates this file and rewrites it when the scaffold upgrades.

## Run it locally

```sh
git clone <content repository> ../$(basename $PWD)-content
npm install
npm run dev
```

The hub opens at http://localhost:3000/pagekit and the viewer at http://localhost:3001. The content API runs on the content checkout. No sign-in is needed locally.

Hub edits land in the content checkout. Commit and push them there to publish.

## Requirements

- Node and Go. The content API builds with `go run` on first start.
- A GitHub Packages token for the `@versa-stack` packages. Add these lines to `~/.npmrc`:

```ini
@versa-stack:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=<token>
```

The packages install from GitHub Packages.

## Build

The viewer build reads every published page from the content API, so start the API first. Keep `npm run dev` running in a second terminal, or run the API alone:

```sh
GOPRIVATE='github.com/versa-stack/*' PAGEKIT_API_ADDR=127.0.0.1:8080 PAGEKIT_CONTENT_DIR=../$(basename $PWD)-content PAGEKIT_API_ALLOW_UNAUTHENTICATED=true go run github.com/versa-stack/pagekit-api/cmd/pagekit-api@v0.1.1
```

Then build, with the site URL the sitemap and `llms.txt` need:

```sh
NUXT_SITE_URL=http://localhost:3001 npm run build --workspace apps/viewer
npm run build --workspace apps/hub
```

The viewer build fails when the content API is unreachable or a published page does not render. `PAGEKIT_API_READ_URL` points the build at an API on another address.

## Settings

| Variable | Default |
|---|---|
| `PAGEKIT_CONTENT_DIR` | `../<this repository>-content` |
| `PAGEKIT_API_BIN` | unset: `go run` the pinned content API |
| `PAGEKIT_API_PORT` | `8080` |
| `PAGEKIT_HUB_PORT` | `3000` |
| `PAGEKIT_VIEWER_PORT` | `3001` |
