<p align="center"><a href="https://asciiverse.sh"><img src="https://asciiverse.sh/img/logo.png" alt="Asciiverse: where text comes alive" width="396"></a></p>

> Part of [Asciiverse](https://asciiverse.sh), a free collection of over 400 terminal games and programs, old and new, installed and launched by one small client, [av](https://asciiverse.sh/get-av.html).

> **In the terminal:** this is the Asciiverse edition. Install and start it
> with [av](https://asciiverse.sh): `av install rogue-sea`, then pick it in
> av. To build it yourself: `make -f asciiverse/Makefile`, then
> `./out/rogue-sea`. What changed, and how it runs, is in
> [PATCHES.md](PATCHES.md); the author's permission in
> [PERMISSION.md](PERMISSION.md).

# Rogue Sea

*A 7-day rogue-like turn-based raster-tiled naval-themed keyboard-controlled typescript-authored game*

[Play it online in yer browser!](https://ondras.github.io/rogue-sea/)

![Screenshot](screenshot.png)

## Main features

  - Sea, ships, islands, cannons, pirates
  - Zoomable map
  - Multi-tile entities
  - Three ship sizes
  - Procedurally generated sea/islands
  - WebGL rendering via [fastiles](https://github.com/ondras/fastiles)
  - Spatial audio via [PannerNode](https://developer.mozilla.org/en-US/docs/Web/API/PannerNode)
  - Control using arrows, AWD or vim-keys
  - Tutorial

## Development

```sh
git clone ...
npm i
npm run build
```
