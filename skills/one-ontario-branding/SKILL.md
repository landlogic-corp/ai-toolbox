---
name: one-ontario-branding
description: One Ontario brand guidelines, with the official logos, colours, fonts, shapes, icons, example images and writing rules. Use this skill whenever you create, edit, review or style anything for One Ontario, including documents, reports, letters, slide decks, social posts, announcements, partner lockups, web pages, app screens, emails, covers, infographics, graphics or written copy, even if the user just says "make it on brand", "use our branding" or "OO style". Also use it to check existing work against the One Ontario brand.
---

# One Ontario Branding

This skill holds everything for the One Ontario brand: the master asset files (`assets/`), the full guidelines copied from the website (`guidelines.md`), the example images shown on the website (`site-images/`), and extra notes for AI (`references/`). If anything here disagrees with `guidelines.md`, follow `guidelines.md`: it comes straight from the website, which is the source of truth. Everything One Ontario makes should look and sound like it came from the same team.

This skill covers One Ontario only. Other brands (LandLogic, Node Ventures, AECO Innovation Lab) have their own skills. Never mix two brands' colours, fonts or shapes in one piece, except in a partner lockup.

## How to work

1. **Work out what's being made**: document, deck, social post, cover, web/app UI, email, or written copy only.
2. **Read the guidelines and references you need.** Always read `guidelines.md` first, then skim `references/brand-standards.md`. Add `references/language-and-positioning.md` for any writing. Add `references/recipes.md` for the layout recipe that matches the output.
3. **Look at the examples.** Before making something that has an example on the website (an infographic, a document page, a social post, a photo choice), open the matching images in `site-images/` and match their style. Images marked "Bad example" show what to avoid.
4. **Use the real files from `assets/`.** Never redraw, retype or approximate the logo, the shapes or the icons. Embed the actual SVG/PNG. Copy fonts from `assets/fonts/` if the output needs embedded fonts.
5. **Build it**, following the recipe.
6. **Run the QA checklist** at the end of this file before you hand anything back, and fix what fails.

If you can't place a real asset (for example the output format can't hold images), leave a clearly labelled placeholder and say so. Never fake the logo with text.

## The essentials

These are the rules people most often get wrong. The full detail is in the references.

**Name**: always "One Ontario". Two words, a space, and a capital O on each word. Never "OneOntario", "Oneontario", "One ontario" or "One-Ontario".

**Logo**: the stacked ONE / ONTARIO wordmark with a shared "O".
| Background | File |
|---|---|
| White or Light Blue (default) | `assets/logos/one-ontario-logo-primary.svg` / `.png` |
| Dark Blue or dark photo | `assets/logos/one-ontario-logo-reversed.svg` / `.png` |
| Bold Blue | `assets/logos/one-ontario-logo-on-bold-blue.svg` / `.png` |
| Only when colour isn't possible | `assets/logos/one-ontario-logo-black.*` / `one-ontario-logo-white.*` |

Always use a colour version unless black or white is genuinely required. Clear space is the height of the O circle on every side. Minimum width is 75px on screen or 25mm in print.

**Colour**: Dark Blue `#173D81`, Bold Blue `#238CFF`, Light Blue `#E9F4FF`, Yellow `#FFCD00`, Orange `#FF5C33`. Blues lead. Yellow and Orange are accents. Layouts are either a **light theme** (white or Light Blue grounds, used for most pages) or a **dark theme** (Dark Blue ground, used for covers and pages that need emphasis).

**Type**: Rethink Sans for everything (`assets/fonts/`). Use Arial only where a custom font can't travel, such as emails or Word files people will edit. Use Nunito only if Rethink Sans is truly unavailable, for example in Canva. Set letter-spacing (tracking) to 0 on all text. Headlines are Bold and Dark Blue. Subheadings are Bold Blue. Labels are Bold Blue, bold and uppercase.

**Accessibility**: all text must meet WCAG AA. Bold Blue, Orange and Yellow text is for large accent text only. Never put Orange on Light Blue, Yellow on White, Light Blue on White, or Orange or Yellow on Bold Blue. The full pairing table is in `brand-standards.md`.

**Writing**: headlines use sentence case and end with a period by default. Capitalize proper names and formal titles (One Ontario, Advisory Agreement). Avoid em dashes unless one is truly needed. The tone is warm, professional and authoritative, and should read as written by a person, so avoid stock AI phrasing like "That matters because…". Use active, confident language ("We've developed", "We lead", "We work with").

**Covers and interior pages**: covers use the dark theme. For decks, start from `site-images/impl-slide-cover.jpg`; for documents, start from the Adviser package cover background (`site-images/doc-1.jpg`). Reversed logo top left, an Orange tag naming the document type, a large white title, a short intro or subtitle, and contact details at the bottom. Interior slides are a solid colour (white, Light Blue or Dark Blue). Interior document pages are usually white, unless it's a graphic or section page. On interior pages, use only the line versions of the shapes (the outline rings or the stripes), low contrast to the background: Light Blue on white, white on Light Blue, Blue 600 or Blue 800 on Dark Blue. No filled shapes and no bright shapes floating around interior pages. Bright accent shapes belong on covers.

**Document header**: every interior document page has the same header, unless otherwise described: a full-width Light Blue band across the top, the primary logo on the left aligned to the text margin, and the document type on the right, small, bold and Dark Blue. Covers and back covers have no header.

**Headline line breaks**: on interior slides and pages, a headline never ends with a single word on its last line. Join the last two words with a non-breaking space (`&nbsp;` on the web, plus `text-wrap: pretty` on headings). Covers are exempt.

**Partner lockups**: the One Ontario logo, a thin vertical line with space on either side, then the partner logo, at the same visual size so neither dominates. Don't use a "+" sign. Older posts used one, and it has been retired.

## Asset map

```
assets/
├── logos/          primary, reversed, on-bold-blue, black, white (SVG + PNG); greyscale (PNG)
│   └── alternates/ powered-by-LandLogic (colour, reversed), portal (reversed), square (JPG)
├── shapes/         <colour>/<shape>.png
│                   colours: blue-200, blue-400, blue-600, blue-800, orange, yellow, white (+ light-blue: quarter-ring, hatching, hatching-fine)
│                   shapes: circle, half-circle, cup, quarter-ring, ring, quarter-disc, hatching, hatching-fine
│                   extra: line-rings.png (thin outline rings) in blue-200, blue-600, blue-800, light-blue and white
├── icons/          outline brand icons (some in a Light Blue circle): 3d-model, adviser, ai, checklist, city, cloud-data, community, community-focus, community-focus-circle, cycle, data-exchange, data-search, decision, engagement, family, funding, funding-support, goal, government, growth, home, housing-finance, housing-support, hub, innovation, investment-growth, leadership, location, mobile-app, network, partnership, performance, progress, progression, property, public-funding, pyramid, school, secure-communication, site-analysis, structure-review, systems-integration, target-audience, workflow
├── fonts/          Rethink Sans variable TTFs (regular and italic, every weight), OFL licence
└── examples/       older samples not shown on the website: back cover, RCI post, article post (the other examples are in site-images/)
```

Design decks, documents and letters yourself, following the rules and the example images. The older example posts (`examples/` and `site-images/post-*.jpg`) predate two current rules: they use Nunito and the "+" lockup. Follow their layout, not their typeface or lockup.

## Reference files

| File | Read when |
|---|---|
| `guidelines.md` | Always, first. The whole website, page by page (generated; the source of truth) |
| `site-images/` | Before making anything the website shows examples of. Open the images and look at them |
| `references/brand-standards.md` | Always. Logo, colour, themes, contrast, type, graphics, icons, imagery, layout and components |
| `references/language-and-positioning.md` | Any writing: headlines, copy, captions, posts, emails, proposals |
| `references/recipes.md` | Building a specific output: social post, article graphic, document, cover, slides, web/app UI, email |
| `references/tokens.css` | Web or app work, or whenever you need exact values in code |

## QA checklist

Check every item before you return work:

- [ ] The name is written "One Ontario" everywhere.
- [ ] The real logo file is used, in the right version for its background, with clear space and at least the minimum size.
- [ ] Backgrounds follow the light or dark theme.
- [ ] Type is Rethink Sans with tracking 0 (or Arial only where a custom font can't be used).
- [ ] Headlines are Bold, Dark Blue (white on dark), sentence case and end with a period.
- [ ] Every text and background pair passes WCAG AA, and nothing from the "never use" list appears.
- [ ] Covers are dark theme. Interior pages are a solid colour, with only low-contrast line shapes (outline rings or stripes) and no bright floating shapes.
- [ ] Every interior document page has the same Light Blue header band with the logo and document type.
- [ ] No interior headline ends with a single word on its last line.
- [ ] Shapes come from `assets/shapes`: 1 to 4 per layout, flat, rotated only in 90° steps, never making the layout busy or text hard to read.
- [ ] Orange and Yellow are used sparingly.
- [ ] Partner lockups use the vertical line, not a "+".
- [ ] Copy reads as human: active voice, no needless em dashes, no stock AI phrases, Canadian spelling.
