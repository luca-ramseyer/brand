# Luca Ramseyer brand guide · 3.1

The first screen should answer three questions. Who is Luca, what does he do, and where can I see the work? Start with his name, his work in detection engineering and a link to Raml KQL. Leave room for the lake.

[Open the illustrated guide](style-guide.html) or [download the tokens](tokens.json).

## Name and marks

Use **Luca Ramseyer**, **lram.ch**, **luca@raml.ch** and the GitHub handle **luca-ramseyer**. Keep product spellings, including Raml KQL, CatKai Breeder and Lram Health. Keep kql.raml.ch as the KQL documentation address.

- Set the full name in Schibsted Grotesk 600, natural case, −0.055em tracking. Keep one L cap height clear on every side. Use at 180px wide or more. A break between the names is fine.
- Use [the LR monogram](assets/monogram.svg) at 44px wide or more. The raised cross is part of the drawing. Keep clear space equal to a quarter of the mark width.
- At smaller sizes use [the flat cross](assets/favicon.svg), down to 16px. Centre the cross at 62% span and 21.5% arm thickness inside a square with 10% corner radius. Keep a quarter-width clear.
- Preserve the proportions, contrast and orientation. Avoid outlines, embossing, shadows, rotation and busy backgrounds. Use the supplied dark rendering of the letters. Never rebuild the mark from a plus sign.

## Colour

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| Paper | #FAFAF8 | #171B1E | Snow by day, Night after dark. Also text on ink and red |
| Surface | #FFFFFF | #202629 | Fields and panels |
| Well | #EBEDEB | #111518 | Code and secondary controls |
| Ink | #191C1E | #FAFAF8 | Name, headings, primary controls |
| Body | #353B3E | #DADFE1 | Prose |
| Muted | #535B60 | #ADB7BB | Slate captions |
| Stone | #747D80 | #899598 | Control outlines and chart marks |
| Line | #D9DDDC | #394247 | Decorative separators |
| Red | #C52432 | #FF858B | Swiss red, Alpine rose for dark UI. Focus and emphasis |
| Red deep | #A21524 | #FFA8AD | Active links |
| Good | #27604E | #97D7BC | Positive status with text |
| Mist | #E4EFEB | #233542 | One diagram ground |
| Pine | #163F45 | #ACE1C9 | Skills and diagram paths |

Use the CSS variables. The screen theme follows the system, print uses the light set. Set the page theme colour to the matching paper. Chart series use chart-1 through chart-5. Start in ink, give the important series red and distinguish lines with direct labels or patterns.

## Illustration and icons

Draw flat, overlapping SVG shapes. Use a distant skyline, a middle layer with one detail that gives scale, and a broken waterline. Place the landscape beside the text, below it on phones. Keep the text selectable and clear of the image. Reserve the largest scene for the opening. End at the Aare. Admin screens need only the mark and functional icons.

| Time | Scene | Palette |
| --- | --- | --- |
| Dawn | [Alpine lake](assets/alps.svg) | Sun #FFC487, ice #99B6CB, rock #425F78, water #52AEAF, pine #163F45, train #D32933 |
| Sunset | [Aare in Münsingen](assets/aare-muensingen.svg) | Sun #FFB779, water #46A9A6, trees #205764, swim cap #D32933 |
| Sunset | [Aare in Bern](assets/aare.svg) | Sun #FFB779, houses #FFF1D3, roofs #AD5543, water #46A9A6, pine #205764 |
| Night | All three scenes | Moon #FFF2CB, rock #283C58, lake #275775, pine #0D2632, windows #FFCB7C, train #EE5553 |

Use the wooded river with swimmers for the childhood story in Münsingen. Use the rooftops and bridge for Bern. Both views are stylised. Keep these colours inside the drawings and use the interface palette for text. Preserve the contours at night and switch the moon, windows and reflections through the SVG media query.

- [Project illustrations](assets/projects.svg) use a diagram for the query and smaller silhouettes for tools and interests. Pair the [printer](assets/workshop.svg) and [sheet music](assets/piano.svg) with live text. The playable octave uses ivory #FFFAF0, ebony #173645, glacier lettering #425F78 and a gold #FFC487 press state. Keep sound off until a user plays a key.
- [Line icons](assets/icons.svg) use a 24 × 24 viewBox with 1.75-unit strokes, round ends and round joins. Display at 20px using currentColor and leave 8px to the label. Use the icon class from base.css. Hide redundant art with an empty alt or aria-hidden. Label icon-only actions and describe diagrams in nearby text.

## Type and spacing

| Role | Size | Weight | Leading |
| --- | --- | --- | --- |
| Name and display | 48–104px | 600 | 0.97 |
| Page title | 32–48px | 600 | 1.12 |
| Section | 26–32px | 600 | 1.12 |
| Project | 22px | 600 | 1.12 |
| Lead | 18–20px | 400 | 1.5 |
| Body | 16px | 400 | 1.55 |
| Label | 14px | 500 | 1.55 |

Set Schibsted Grotesk throughout. Major story headings can reach 44px. Use −0.035em for headings. Keep small text untracked and use tabular figures for aligned dates. Use system monospace for code. Cormorant Garamond remains available for earlier Pages wordmarks.

Start with a single column and 20px gutters that respect screen cutouts. Split the opening at 768px. Cap content at 1168px and prose at 64ch. Left-align paragraphs. Use a 4px grid with primary steps of 8, 16, 24, 32, 48, 64 and 96px. Keep 8–16px inside groups and 48–96px between sections. Controls use 8px corners, cards 12px and large panels 16px. Avoid repeated containers around ordinary lists.

## Interaction and accessibility

- Use a real link for navigation and a button for actions. Make controls 48px high where possible, leave 8px between targets, and use a 16px minimum for input text.
- Leave a 3px focus outline with a 4px offset. Use an inset contrasting outline on piano keys. Keep keyboard shortcuts scoped to the focused instrument. Let people skip navigation and zoom.
- Require 4.5:1 for normal text and 3:1 for large text and essential non-text marks. Underline links in prose. Pair colour with shape or text. Check labels, error descriptions, narrow reflow, high contrast and both themes.
- Use 160ms for colour, 100ms for press feedback and at most 240ms for requested reveals. Ease with cubic-bezier(0.2, 0, 0, 1). Keep initial render still. Honour reduced motion and avoid essential hover-only actions.

## Voice and applications

Write in the first person for the portfolio. Use short sentences and a dry observation when it earns its place. Explain the task, who it helps and where the reader can verify it. Prefer “Each row shows its tenant and workspace” to a promise of effortless analysis. Keep copy factual. Label unfinished qualifications. Keep personal measurements, client data and unverified details out of public examples.

Use live text with a small cross for email. Use the supplied 1024px avatars for profile images. Choose the 1500 × 500 banner for X, 1584 × 396 for LinkedIn and 1200 × 630 for page previews. Leave the profile photo area clear. Both desktop and phone wallpapers use the night scene.

## Files and licences

Load [fonts](fonts/fonts.css), [tokens](tokens/tokens.css) and [base styles](base.css) in order. Keep the [OFL notices](fonts/README.md) with all distributed font files. The illustrations and icons are original SVG artwork for this identity. The portfolio uses the original employer logos only beside the respective roles.
