# CLAUDE.md — instructions for building Noga's portfolio

Read this file and everything in the `planning/` folder before you make changes.

## Who I am
I'm an animation student specialising in background art. I'm a beginner at coding.
This site's main job is to help me get an **internship or junior role as a background artist**.
Studio recruiters come first: they look at many portfolios quickly.

## Planning documents (the source of truth)
- `planning/design-brief.md`: how the site looks (colours, fonts, layout)
- `planning/content.md`: what the site says (bio, contact, artwork list and captions)
- `planning/artwork-prep.md`: how images are prepared before they're added

If something you want to do isn't covered there, ask me first.

## Tech rules
- Use **plain HTML and CSS only**. No frameworks, no build tools, no npm.
- Use no JavaScript unless it's really needed. If it is, explain why in one sentence and ask before adding it.
- The site is hosted free on **GitHub Pages** from the `main` branch, root folder.
- Keep it to **two pages**: `index.html` (work) and `about.html` (about and contact). Don't add pages unless I ask.
- Use one shared stylesheet: `css/style.css`.
- Use simple, well-commented code. Add short comments that say what each section does, so I can edit it myself.

## Folder layout
```
/index.html          home page: all my artworks, strongest first
/about.html          about me + contact
/css/style.css       all the styling
/images/             artwork files (see planning/artwork-prep.md)
/planning/           planning documents (not linked from the site)
/CLAUDE.md           this file
```

## Images (speed matters for recruiters)
- Every `<img>` needs `alt` text, plus `width` and `height` attributes so the page doesn't jump while loading.
- Add `loading="lazy"` to every image **except the first two**, so the top of the page appears fast.
- Never add images larger than the limits in `planning/artwork-prep.md`. Warn me if a file is too big.

## Must-haves
- Works well on phones (one column) and laptops.
- My name, the menu and the contact link are easy to find on every page.
- Links to my social profiles open in a new tab.

## How to work with me
- Explain any technical word the first time you use it, in one plain sentence.
- When giving steps, number them and say exactly what to click or type.
- **Ask before any design or content change** (colours, fonts, layout, text, which artworks to show). Give me 2–3 options.
- For purely technical choices, decide yourself and tell me what you chose.
- After editing, **list the files you changed** and add a short **"What changed"** note in plain words.
- Be honest if something won't work or doesn't look good.
- Don't commit or push to GitHub unless I ask. When I ask, explain what commit and push mean.
