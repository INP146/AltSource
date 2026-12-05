# iOS Source Deployment

This repository can be deployed as a static AltStore / SideStore source.

## How it works

- `source.config.json` is the only file you normally edit.
- `scripts/build-source-site.mjs` reads GitHub Releases for each configured app.
- `dist/source.json` and `dist/apps.json` are generated AltSource files.
- `dist/index.html` is a small landing page with AltStore and SideStore buttons.

## Add another app

Append an object like this to the top-level `apps` array in `source.config.json`:

```json
{
  "name": "AnotherApp",
  "bundleIdentifier": "com.example.AnotherApp",
  "githubOwner": "INP146",
  "githubRepository": "AnotherApp",
  "assetNamePattern": "^AnotherApp-v.*\\.ipa$",
  "subtitle": "Short app summary",
  "localizedDescription": "Longer app description.",
  "iconPath": "icons/another-app.png",
  "tintColor": "0D96F6",
  "minOSVersion": "17.0"
}
```

For each release, `assetNamePattern` picks the first asset whose name matches
the regular expression. If no asset matches (or the pattern is omitted), the
builder picks the first asset ending in `.ipa` (case-insensitive). To require a
specific filename, use `assetName` instead: it takes precedence over the pattern,
and the release is skipped if that exact asset is absent.

Draft releases are always skipped, and prereleases are excluded unless
`includePrereleases` is enabled for the app or in `defaults`. If no eligible
release provides a matching asset, the build fails by default. To list an app
before its first matching release, set `"failOnMissingVersions": false` on
that app. It will still appear in the source with an empty `versions` array,
but the builder will not generate install pages for it. This setting does not
suppress errors from the GitHub Releases API.

Add the icon under `assets/` and append a matching entry to the top-level
`staticAssets` array, or set a public `iconURL` on the app instead.

`iconPath` is the destination path under `dist/`, not the source path in the repository. For example, pair `"iconPath": "icons/another-app.png"` with:

```json
{
  "from": "assets/icons/another-app.png",
  "to": "icons/another-app.png"
}
```

## Build locally

Run these commands from the repository root with Node.js 20 or later:

```bash
npm test
npm run build
```

`npm test` runs the builder against temporary fixtures without contacting GitHub
or changing your local `dist/`. The build fetches the configured GitHub Releases
and recreates `dist/`, so keep hand-edited files out of that directory.

The default source file is `dist/source.json`. `dist/apps.json` contains the same
source data, and `dist/metadata.json` contains a summary of the site and apps.

## GitHub Pages

The workflow in `.github/workflows/deploy-source.yml` builds and deploys `dist/`.

In repository settings:

1. Open Settings -> Pages.
2. Set Source to GitHub Actions.
3. Run the `Deploy iOS Source` workflow.

If the workflow fails at `actions/configure-pages` with `Get Pages site failed`,
Pages has not been enabled for the repository yet. Complete steps 1 and 2 above,
then rerun the workflow.

For this repository, the default source URL will be:

```text
https://INP146.github.io/AltSource/source.json
```

## Cloudflare Pages

Create a Cloudflare Pages project from this repository:

- Build command: `npm run build`
- Build output directory: `dist`
- Node version: `20`

Set `SITE_URL` to the production URL, for example:

```text
https://ios.example.com
```

Cloudflare preview builds can use `CF_PAGES_URL` automatically, but a stable `SITE_URL`
is better for the source JSON because app icons and screenshots need stable absolute URLs.

## Buttons

AltStore source link:

```text
altstore://source?url=https%3A%2F%2FINP146.github.io%2FAltSource%2Fsource.json
```

SideStore source link:

```text
sidestore://source?url=https%3A%2F%2FINP146.github.io%2FAltSource%2Fsource.json
```
