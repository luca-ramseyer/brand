# Luca Ramseyer brand, version 3.1

Use [the guide](style-guide.md) and [the live examples](style-guide.html) for lram.ch, Pages and shared graphics.

- Keep Luca Ramseyer, lram.ch, luca@raml.ch and luca-ramseyer distinct. Preserve Raml KQL, kql.raml.ch, CatKai Breeder and Lram Health. Verify projects, credentials and employer names against the original sources.
- Write short, specific sentences. Prefer first person on the portfolio. Leave private data and unconfirmed claims out.
- Use Schibsted Grotesk 400, 500 and 600. Local WOFF2 only. Keep the matching OFL notices. Cormorant Garamond supports older documents.
- Use the supplied monogram at 44px or above and flat cross from 16px. Keep their geometry. No clay shadows, tracked capitals, numbered decoration or generic cards.
- Use the interface colours in tokens.json. Keep the illustration palette in the artwork. Draw landscapes as responsive SVG with system dark mode. Put one broad scene on a profile, small spot illustrations near the work and a quiet river at the end. Keep forms clear.
- Draw icons on the 24-unit grid with 1.75-unit round strokes. Use currentColor and the icon class. Label controls and hide redundant pictures.
- Use 4px spacing increments, 20px safe gutters and 64ch text. Design for touch at 360px first. Keep focus visible, preserve zoom, support reduced motion, and require explicit interaction for sound.
- Load fonts/fonts.css, tokens/tokens.css and base.css in order. Tailwind v4 uses tokens/theme.css. Keep the published Pages class names and legacy variables stable.
- Edit values in tokens.json, run `python3 build_tokens.py`, then update human examples and check both themes. The generator writes both CSS files and embeds JSON in the guide. Never edit those outputs by hand.
- Test 390, 768 and 1440px, keyboard navigation, 320px reflow, contrast, local fonts and asset paths. Keep URLs for existing avatars, banners and wallpapers stable.
