# Wand releases

<img src="https://raw.githubusercontent.com/OpenCoven/.github/93d44fab673718401cf8374d1a579813c163db1b/profile/assets/readme-kit/workspace.svg" width="100%" alt="" />

Signed and notarized builds of **Wand**, the OpenCoven menu bar companion for
macOS 26 or later. This repository hosts release downloads only; the source is
developed privately.

## Install

With Homebrew:

    brew install --cask opencoven/tap/wand

Or download `Wand-macOS.zip` from the [latest release](../../releases),
check it with `shasum -a 256 -c Wand-macOS.zip.sha256`, and move `Wand.app` to
`/Applications`.

Every build is Developer ID signed by Soul Protocol LLC (team `9LR8Z8UQ9X`),
notarized by Apple, and stapled. After installing, Wand updates itself from
**Settings > Updates**.
