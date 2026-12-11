# Luca Ramseyer brand · 3.1

[Illustrated guide](style-guide.html) · [Written guide](style-guide.md) · [Agent rules](AGENTS.md)

The lram.ch identity pairs Schibsted Grotesk with the LR monogram, a flat Swiss cross and hand-drawn views of the Alps and the Aare. The landscape follows the system theme. The guide needs no build to view.

## Use the brand

Serve the directory with `python3 -m http.server 4174 --bind 127.0.0.1` and open http://127.0.0.1:4174/style-guide.html. Serve SVG sprites from the same origin.

```html
<link rel="stylesheet" href="fonts/fonts.css">
<link rel="stylesheet" href="tokens/tokens.css">
<link rel="stylesheet" href="base.css">
```

Tailwind v4 projects can import `tokens/theme.css` after Tailwind. The base sheet is optional for projects with their own components. Preserve `assets/` paths and keep the matching [OFL notices](fonts/README.md) with distributed fonts.

## Update the system

Edit `tokens.json` and run `python3 build_tokens.py`. It regenerates plain and Tailwind CSS and the JSON embedded in the HTML guide. The guide links directly to the same CSS as the portfolio. Check the reference tables and the fills in standalone SVGs when changing colours.

Copy the generated CSS, base styles, local fonts, licences and required artwork into the portfolio and Pages. Both use checked-in files. The Pages component sheet at `public/brand.css` also supports older published documents. Its old shadow variables resolve to transparent shadows, preserving existing compound declarations.
