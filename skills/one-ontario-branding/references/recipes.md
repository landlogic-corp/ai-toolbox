# One Ontario layout recipes

Use the recipe that matches the output. All recipes assume the rules in `brand-standards.md`: Rethink Sans, tracking 0, WCAG AA, and real assets from `assets/`.

## Contents
- Social announcement post
- Article / blog graphic
- Video (1:1)
- Document cover (dark theme)
- Document interiors
- Letters and memos
- Slides
- Web and app UI
- Email

---

## Social announcement post (1080 × 1350, 4:5)
Reference: `site-images/post-landlogic.jpg`, `site-images/post-rescon.jpg`, `assets/examples/post-rci.jpg`. Copy their layout, but use Rethink Sans and the vertical-line lockup.

1. Use a Light Blue `#E9F4FF` background.
2. Place a shape cluster top right, bleeding off the edge: `shapes/blue-200/hatching.png`, `shapes/orange/cup.png` and `shapes/yellow/quarter-ring.png`, or similar.
3. Add the label at top left, with margins of about 108px (10%): "ANNOUNCEMENT", Bold, uppercase, Bold Blue, at least 19px bold equivalent for contrast.
4. Add the headline below it: 88–96px Bold, Dark Blue, at most three lines, sentence case, ending with a period.
5. Run a photo strip full width across the lower half (about y 580 to y 1145).
6. Overlap the top edge of the photo with a white panel: about 108px side margins and 60px padding, holding one or two sentences at 44–48px Medium in Bold Blue (large text, so it passes) or Dark Blue.
7. Footer, bottom left: the primary logo (about 300px wide), a thin vertical line, then the partner logo at equal visual size.

## Article / blog graphic
Same layout as the announcement post, with the label "ARTICLE", a Dark Blue headline, and a white panel for the subtitle with the key name in Bold. The photo runs to the bottom with no footer logo. Don't set the label in Orange on Light Blue, because it fails contrast; use Bold Blue or Dark Blue.

## Video (1:1)
A Light Blue top band with the headline and a shape cluster, an aerial photo below, and a white caption panel. Use Rethink Sans only.

## Document cover (dark theme)
Reference: `site-images/doc-1.jpg`. Use the dark theme. You can start with the background from the Adviser package cover.
- The reversed logo (`one-ontario-logo-reversed`) sits top left.
- A small Orange tag (6px radius, Dark Blue text) names the document type, such as "Adviser package".
- The title is very large, Bold and white, on one or two lines.
- A short intro or subtitle in Bold Blue or Blue 200 at large size.
- Contact details go at the bottom in small white bold text.

## Document interiors
Reference: `site-images/doc-2.jpg` to `doc-4.jpg`, and `assets/examples/adviser-package-p5-back.jpg` for the back cover.
These are a starting point. Documents can be changed and adapted as long as they still follow the brand.
- Interior pages are usually white, unless it's a graphic or section page. If a page has background shapes, use only the outline rings or stripes, low contrast to the background. No bright shapes floating around the page.
- Every interior page has the same header, unless otherwise described: a full-width Light Blue band across the top, the primary logo on the left aligned to the text margin, and the document type on the right (for example "Adviser package"), small, bold and Dark Blue. Covers and back covers have no header. In Word, the band and logo sit in the page header behind the text, and the document type is live text. Reference: `site-images/doc-header-example.jpg`.
- Headlines never end with a single word on their last line.
- Pages have a narrow left column for section titles ("Who we are") and a wide right column for text.
- A thin rule sits above each section. The lead sentence of each section is bold.
- Body text is Rethink Sans Medium, about 9.5–10.5pt, in Blue 900 `#002040` or Dark Blue.
- Feature pages are dark theme, with orange outline icons beside short headings.
- Footer: "One Ontario [document name]" and the page number, small, in Bold Blue.
- The back cover is Dark Blue, with the logo and contact details.

## Letters and memos
Design it yourself in the format the user is working in, following these rules. If the document will be shared and edited by others in Word, Arial is acceptable as the font.

## Slides
Design it yourself in the format the user is working in, following these rules.
These are a starting point. Decks can be changed and adapted as long as they still follow the brand.
- The cover uses the dark theme. Start from `site-images/impl-slide-cover.jpg`: reversed logo top left, an Orange tag naming the document type, a large white title, a subtitle in a lighter blue and contact details at the bottom, with large brand shapes in the background.
- Interior slides are a solid colour: white, Light Blue or Dark Blue. Use only the line versions of the shapes (the large outline rings `shapes/<colour>/line-rings.png` or the stripes `hatching` / `hatching-fine`), at full colour but low contrast to the background: Light Blue on white, white on Light Blue, Blue 600 or Blue 800 on Dark Blue. No filled shapes, and no bright shapes floating around the page. Examples: `site-images/impl-slide-phase1.jpg`, `site-images/impl-slide-ask.jpg`.
- Headlines are Dark Blue (white on Dark Blue), and body text is Dark Blue.
- On interior slides, a headline never ends with a single word on its last line. Covers are exempt.
- Keep the logo small, bottom left.
- Headlines are 40–54pt Bold and body text is 16–20pt.
- Use one idea per slide and no more than three type sizes.

## Web and app UI
- The page is white, with Light Blue surfaces to group information and white cards on Light Blue.
- Headings are Dark Blue Bold, subheadings Bold Blue, and body text Dark Blue Medium.
- Primary buttons are Dark Blue with white text. Secondary buttons use an outline. Controls and buttons have a 6–8px radius, and nothing is pill-shaped.
- Links use the text colour and are underlined.
- Icons are simple outlines. Spacing follows the 8px system.
- Use the values in `tokens.css`.

## Email
Use Arial (or the system font), Dark Blue text on white, and the primary logo as a PNG at least 150px wide in the header. Keep layouts single-column with a Dark Blue button for the main action.
