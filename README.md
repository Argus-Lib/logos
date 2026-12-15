# Argus logos

Shared brand assets for the Argus-Lib organization — the monochrome geometric
"A" monogram and the ARGUS word lockup. One canonical repository so every
project, the website and partner integrations pull the same files via a stable
URL.

## Contents

```
svg/     editable vectors (infinite scaling)
  argus-monogram.svg            monogram, ink #16181D on light
  argus-monogram-reverse.svg    monogram, reverse #F5F8FF on dark
  argus-lockup.svg              ARGUS word lockup, light
  argus-lockup-reverse.svg      ARGUS word lockup, reverse
png/     raster exports (transparent background)
  monogram-{32,64,128,256,512}.png
  monogram-transparent.png      1024×1024
  monogram-reverse-transparent.png
  lockup-transparent.png        1451×1108
  lockup-reverse-transparent.png
source/  original bitmap masters (1024×1024), the SVG tracing source
index.html  visual preview (open locally or via GitHub Pages)
```

## Palette

| Name | Value | Use |
|---|---|---|
| Ink | `#16181D` | primary mark on light backgrounds |
| Reverse | `#F5F8FF` | mark on dark backgrounds |
| Grey | `#9AA3AD` | secondary text in the lockup |
| Canvas | `#F3F5F7` | light preview surface |

## Usage

Direct raw URLs (CDN-friendly, cache-busted by commit):

```
https://raw.githubusercontent.com/Argus-Lib/logos/main/svg/argus-monogram.svg
https://raw.githubusercontent.com/Argus-Lib/logos/main/png/monogram-256.png
```

Preview page: **https://argus-lib.github.io/logos/**

Rules of thumb: keep clear space around the mark, use the reverse variant on
dark backgrounds, never recolor or distort — pick the matching file instead.
The lockup text is live SVG `<text>` (Helvetica / Arial fallback); edit the
`<text>` element if you need to change the wording or tracking.

## License

Apache-2.0 — see [LICENSE](LICENSE).
