# Atlas Download Manager Homebrew Tap

The official Homebrew tap for
[Atlas Download Manager](https://github.com/xkam7ar/atlas-download-manager), a
plan-first terminal download manager for video, audio, files, batches, website
mirrors, and open directories.

## Install

```bash
brew install xkam7ar/tap/atlas-download-manager
atlas --version
```

The formula installs Atlas with Python and its complete runtime: `ffmpeg`,
`aria2`, `wget2`, and `wget`.

Do not use `brew install atlas`; Homebrew core's `atlas` formula is an unrelated
database tool that installs the same executable name.

## Upgrade

```bash
brew update
brew upgrade xkam7ar/tap/atlas-download-manager
```

For usage, security, and support documentation, see the
[Atlas repository](https://github.com/xkam7ar/atlas-download-manager).
