# Artwork prep checklist

Do this for every image **before** it goes into the `/images/` folder.
Big files make the site slow, and recruiters leave slow sites.

## 1. Keep your original
Never overwrite your full-size PSD/PNG. Export a **web copy** instead.

## 2. Resize (measured on the longest side)
| Where it appears | Longest side | Target file size |
|---|---|---|
| Full-width (hero pieces) | **2400 px** | under **600 KB** |
| Half-width (pairs) | **1600 px** | under **350 KB** |

*Why 2400px when the column is ~1100px wide? High-resolution screens, like most laptops and phones, need about 2× the pixels to look sharp.*

## 3. File type
- **JPG** for paintings and backgrounds. Use this almost always.
- **PNG** only for flat graphics with sharp edges and few colours. It's rare for backgrounds.
- (WebP is smaller still, but stick with JPG until the site works. We can upgrade later.)

## 4. Compression
- In Photoshop, use **File → Export → Export As…** → Format **JPG** → Quality **70–80%**.
- Or use the free website **squoosh.app**: drop the image in, choose *MozJPEG*, quality **75**, and check the size shown at the bottom right.
- Zoom to 100% and check the gradients in your sky. If you see banding (stripes), raise the quality a little.

## 5. Colour
- Use colour profile **sRGB** (in Export As, tick *Convert to sRGB*). Other profiles can look dull or oversaturated in browsers.

## 6. File names
- lowercase, words joined with hyphens, no spaces or Hebrew letters
- ✅ `harbour-at-dusk.jpg` ❌ `Final FINAL v3 (2).JPG`

## 7. Fill in the table
Add each image's file name, caption and alt text to `planning/content.md`.
*Alt text is a short description of the image for people using screen readers and for Google.*

## Quick check before adding
- [ ] Web copy, not the original
- [ ] Right size (2400px or 1600px longest side)
- [ ] JPG, quality 70–80, under the target size
- [ ] sRGB
- [ ] Good file name
- [ ] Row added in content.md
