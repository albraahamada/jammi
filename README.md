# جمّع · Jammi

**[استخدم الأداة · Open Jammi](https://albraahamada.github.io/jammi/)**

![Jammi turning four scanned pages into one PDF in the browser](docs/demo.gif)

حوّل صور المستندات والملاحظات إلى PDF واحد، ورتّب الصفحات ودوّرها. أداة عربية مجانية تعمل داخل المتصفح دون رفع الصور أو تسجيل حساب.

Jammi turns JPEG, PNG, and WebP images into a single PDF, entirely in your browser. It is a sister project to [Saghir](https://albraahamada.github.io/saghir/).

## Features

- Arabic RTL interface and responsive layout.
- Multiple images, explicit page numbers, numeric filename sorting, accessible move/rotate/remove controls.
- A4, Letter, or image-sized pages; automatic/portrait/landscape orientation; 0/10/20 mm margins.
- 150/200/300 DPI sampling, adjustable JPEG quality, white transparency background.
- Local PDF download with a user-selected filename.
- No runtime dependencies, network requests, tracking, remote fonts, or API keys.

## Run and publish

Open `index.html` in a modern browser, keeping `app.js` beside it. Or serve these files from any static host. GitHub Pages uses main, root folder. No build step.

## Limits and behavior

- Up to 30 images, 20 MB per image, 120 MB of source files combined, and 40 million pixels per decoded image. Large files may still exceed device memory.
- HEIC, SVG, RAW, PDF input, and animation preservation are not supported. Animated PNG/WebP may decode as a single frame.
- Each PDF page is a JPEG image. Text is not selectable/searchable; this is not OCR. Metadata is not preserved. Keep originals.
- Image-sized pages use the selected DPI to determine physical dimensions. Orientation and margins are disabled in that mode.
- The chosen DPI is a target upper limit; source images are never upscaled, and the encoded longest edge is capped at 4096 pixels.
- Compression is lossy. A resulting PDF can be larger than the original images.
- The preview is approximate; actual export centers and fits the complete image without cropping.

## Implementation

Canvas handles image decoding, rotation and JPEG encoding. A small PDF 1.4 writer embeds RGB JPEGs as DCTDecode image XObjects. Object stream lengths and cross-reference offsets are computed in bytes. It does not parse untrusted PDFs or load remote code.

## Demand research

Snapshot checked December 5, 2026. Semrush October 2026 estimates: iLovePDF 303.35M visits, remove.bg 76.53M, TinyPNG 3.86M. These measure entire websites and do not identify a universal number-one tool. In iLovePDF's India keyword table, `jpg to pdf` has estimated monthly volume 7.48M, compared with 5M for `pdf to word` and 4.09M for `pdf to jpg`. This is a market-specific demand signal, not global search volume.

- https://www.semrush.com/website/ilovepdf.com/overview/
- https://www.semrush.com/website/remove.bg/overview/
- https://www.semrush.com/website/tinypng.com/overview/
- https://smallpdf.com/about (company-reported 40M+ monthly users across its PDF tools)

## Contribute

Report browser version, steps, expected results and synthetic sample files. Useful contributions: translations, tests, accessibility and image handling. Do not upload private documents in issues. MIT licensed; see LICENSE. No affiliation with compared products or guaranteed eligibility for grant programs.
