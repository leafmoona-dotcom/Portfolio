# Design brief — Noga's portfolio

**Visual reference:** `planning/mockup.png` (the "Paper & ink" panel). The coloured blocks stand in for artworks.

**Feel:** warm sketchbook. Calm, personal, handmade, with the artwork always the star.

## Colours — "Paper & ink"
No accent colour. All the colour comes from the art.

| Use | Colour | Hex |
|---|---|---|
| Page background (paper) | warm cream | `#F5EFE3` |
| Main text, name, links, footer links (ink) | warm brown (changed 7 Dec 2026, was `#2B241C`) | `#5A3E2B` |
| Secondary text (captions, notes) | soft brown-grey | `#8A7D6B` |
| Thin lines and borders | light brown | `#D9CFBE` |
| Dark card behind each project (added 7 Dec 2026) | deep charcoal | `#1E1E22` |
| Text on the dark card: titles / secondary | cream / light tan | `#F5EFE3` / `#B5A892` |

Each project sits in its own rounded dark card (about 8px corners) so the art pops. The page itself stays cream.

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
2. **Inside each project (updated 7 Dec 2026):** one **big photo** at full column width with its caption, then **small tiles** underneath. The first tile is the big photo itself. **Clicking a tile makes it the big photo; clicking the first tile goes back.** The tile of the photo that is showing is dimmed (opacity 0.45). Pure CSS, no JavaScript. Game Art and Child-like have one image, so they are just a full-width image.
3. **Page order:** The Cookie Heist -> Unknown Chase -> Salty Water -> Game Art -> Sketches -> Child-like.
4. **The Cookie Heist:** big photo is the before/after slider (opens at 15%: mostly painted, a little 3D layout). Tiles: painting, squirrel, tree, night, and a placeholder tile for the film (YouTube link comes later).
5. **Unknown Chase** (was מרדף לא ידוע; the Hebrew name appears only in the caption): main = workshop, 2 tiles. **Salty Water:** main = road, 3 tiles + 1 placeholder tile for an image still to come. **Sketches:** main = forest path, 3 tiles.
6. **Before/after slider (Cookie Heist):** the 3D layout and the painted background sit on top of each other, with a draggable white divider, a round arrow handle, and small "3D layout" / "painted" labels.
7. **One caption per project**, under the main image, on one line:
   **Title** · *project / context · software · year*
   The title is ink and bold. The rest is secondary colour and italic. Small text (about 14px).
8. Spacing: generous gaps between artworks, so each one breathes.
9. **On phones:** everything becomes one column, and tiles go 2 per row.

No big intro text above the art. A recruiter should see a background within one second.

## About & Contact page (`about.html`)
- Short bio (from `content.md`), left-aligned and easy to read (max ~650px line width).
- Optional: a small photo or self-portrait sketch next to the bio. *(Undecided. Ask Noga.)*
- **Contact block:** email shown as a clickable link in large text, then the links to Instagram, ArtStation, LinkedIn and Showreel.
- Add a line saying what I'm looking for: internship or junior role.

## Things to avoid
- Busy textures, animations, or effects that compete with the art.
- Image borders or shadows heavier than a very subtle 2–3px rounded corner.
- Carousels or arrow boxes for now (Noga removed them on 7 Dec 2026). Recruiters scroll, they don't click through.

