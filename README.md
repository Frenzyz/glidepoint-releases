# GlidePoint releases

Public **binary** releases for GlidePoint by Vision Algorithms.
This repository is not the source tree. Source stays in the private
`Frenzyz/GlidePoint` repository.

GlidePoint is a local-first macOS computer-use pointer (`GlidePoint.app`).
Product name is GlidePoint. Copyright Vision Algorithms LLC.

## Download

Use the latest GitHub Release asset (same file Sparkle and the marketing site
use):

**https://github.com/Frenzyz/glidepoint-releases/releases/latest/download/GlidePoint.dmg**

Builds target macOS 14+ on Apple silicon.

In-app updates use [Sparkle 2](https://sparkle-project.org/). The feed is:

**https://frenzyz.github.io/glidepoint-releases/appcast.xml**

(`SUFeedURL` in the app). Raw fallback:
`https://raw.githubusercontent.com/Frenzyz/glidepoint-releases/main/appcast.xml`.

## Layout

- `appcast.xml`: Sparkle 2 feed (written by the local publish script)
- `notes/`: HTML release notes (`0.1.0.html`, ...)

There is no GitHub Actions workflow for notarization or the appcast.

## Publish a build

On a Mac, from the GlidePoint source checkout:

1. `cp packaging/macos/.env.example .env` and fill it locally (never commit it)
2. Run `packaging/macos/make-dmg.sh`, then `packaging/macos/notarize.sh`
3. Run `packaging/macos/publish-update.sh` with `--releases-dir` pointing at
   a clone of this repository and optional `--gh-release` / `--push`

See `packaging/macos/README.md` in Frenzyz/GlidePoint. `gh release` runs on the
laptop. Do not add Actions secrets for Apple or Sparkle.

No release has been published yet. The first public build will be v0.1.0.
