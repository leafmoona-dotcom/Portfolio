# Design brief — Noga's portfolio

**Visual reference:** `planning/mockup.png` (the "Paper & ink" panel). The coloured blocks stand in for artworks.

**Feel:** warm sketchbook. Calm, personal, handmade, with the artwork always the star.

## Colours — "Paper & ink"
No accent colour. All the colour comes from the art.

| Use | Colour | Hex |
|---|---|---|
| Page background (paper) | warm cream | `#F5EFE3` |
| Main text, name, links (ink) | dark brown-black | `#2B241C` |
| Secondary text (captions, notes) | soft brown-grey | `#8A7D6B` |
| Thin lines and borders | light brown | `#D9CFBE` |

- Links: ink colour with an underline. On hover, the underline gets thicker.
- The current page in the menu is underlined.

## Fonts
- **Headings, my name, small handwritten touches:** *Caveat* (handwritten), weight 700.
- **Everything else (body, captions, menu):** *Nunito* (clean and rounded), weights 400 and 700.
- Both load from Google Fonts. Use system fonts as a backup.
- Only use Caveat for short text. Never use it for paragraphs.

## Layout — both pages
- **Top bar:** my name in Caveat on the left, and the menu on the right: `Work` · `About & Contact`.
- **Content column:** centred, about **78% of the screen width**, with a **maximum of ~1100px**. Show cream "paper" margins on both sides. Images must not fill the whole screen width.
- **Footer:** a handwritten `say hello →` link to the About page, plus small links to my socials.

## Home page (`index.html`) — grouped by project, mixed sizes with captions
1. **Projects:** works are grouped by project. Each group starts with the project name as a handwritten title (Caveat, about 38px). Hebrew titles use a different font, because Caveat has no Hebrew letters.
2. **Inside each project:** the first image spans the full column width, then the rest sit two side by side.
3. A wide piece can break back to full width anywhere in the list. `content.md` marks it as `full`.
4. **Before/after slider (Cookie Heist):** the 3D layout and the painted background sit on top of each other, with a draggable white divider, a round ↔ handle, and small "3D layout" / "painted" labels.
5. **Caption under every image**, on one line:
   **Title** · *project / context · software · year*
   The title is ink and bold. The rest is secondary colour and italic. Small text (about 14px).
6. Spacing: generous gaps between artworks, so each one breathes.
7. **On phones:** everything becomes one column, and pairs stack.

No big intro text above the art. A recruiter should see a background within one second.

## About & Contact page (`about.html`)
- Short bio (from `content.md`), left-aligned and easy to read (max ~650px line width).
- Optional: a small photo or self-portrait sketch next to the bio. *(Undecided. Ask Noga.)*
- **Contact block:** email shown as a clickable link in large text, then the links to Instagram, ArtStation, LinkedIn and Showreel.
- Add a line saying what I'm looking for: internship or junior role.

## Things to avoid
- Busy textures, animations, or effects that compete with the art.
- Image borders or shadows heavier than a very subtle 2–3px rounded corner.
- Carousels or sliders. Recruiters scroll, they don't click through.
