# Duckline releases

Signed `.dmg` builds of [Duckline](https://fahadsohail.com/apps/duckline), a Mac menu bar app that
turns copy-paste into a queue.

The site always downloads **`Duckline.dmg`** from this repo's latest release:

```
https://github.com/fhd-codes/duckline-releases/releases/latest/download/Duckline.dmg
```

## Publishing a new version

1. Build it: `./build.sh` in the `duckline` source repo.
2. Rename the output to `Duckline.dmg` (no version number — the filename must stay identical every time).
3. `gh release create vX.Y path/to/Duckline.dmg --repo fhd-codes/duckline-releases --title "Duckline X.Y"`

That's it — no change needed on the website, since the download link always points at this repo's
latest release's `Duckline.dmg` asset.
