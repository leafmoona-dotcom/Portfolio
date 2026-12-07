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

## Home page (`index.html`) — mixed sizes with captions
1. **Hero pieces:** the first 2–3 artworks (my strongest) span the full column width, one after another.
2. **Then pairs:** the remaining works sit two side by side.
3. A wide piece can break back to full width anywhere in the list. `content.md` marks it as `size: full`.
4. **Caption under every image**, on one line:
   **Title** · *project / context · software · year*
   The title is ink and bold. The rest is secondary colour and italic. Small text (about 14px).
5. Spacing: generous gaps between artworks, so each one breathes.
6. **On phones:** everything becomes one column, and pairs stack.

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
