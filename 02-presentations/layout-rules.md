# Slide layout rules

The rules that keep every slide consistent, whoever (or whatever) builds it.

> **Status: complete (first version).** Written from the signed-off slides (1–19) in the [slides template](https://docs.google.com/presentation/d/12cLMgwcRBp7VKIyOsD7nw_SfdtX-6VomW4JtgKs-3xc/edit).

## Slide size and margins

**Slide size:** 16:9 widescreen, 720 × 405 pt (10 × 5.625 in). This is the Google Slides default.

**Margins:** leave 30 pt clear on the left and right, so content runs from 30 pt to 690 pt across the slide. Titles, text, cards, images and the footer all line up on these two edges.

**Bottom edge:** content stops at 376 pt from the top. The strip below is kept for the footer.

**Exceptions:** cover photos, closing-slide photos and the brush stroke can run off the edge of the slide (full bleed).

## Column grid

Slides use a **12-column grid** between the 30 pt margins: 12 columns of 41.25 pt with 15 pt gutters. Each column starts 56.25 pt after the one before.

| Column | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Starts at (pt) | 30 | 86 | 142.5 | 199 | 255 | 311 | 367.5 | 424 | 480 | 536 | 592.5 | 649 |

The last column ends at 690 pt.

**Common splits:**

- **Thirds** (4 columns each): start at 30, 255 and 480 pt. Use for three-part content, three bios or three photos.
- **Halves** (6 columns each): start at 30 and 367.5 pt. Use for side-by-side sections with more text.
- **Sixths** (2 columns each): use for timelines, one column per week or stage.
- **Title plus picture:** title and caption in columns 1–4, photos or logos in columns 5–12.
- **Text beside cards:** a supporting paragraph can sit in columns 8–12 (424–690 pt).

**Cards can break the grid.** Cards are meant to feel like physical objects placed on the slide, so their widths don't need to match the columns. Keep their outer edges inside the margins, and leave 12 pt between cards. See [Cards and drop shadows](#cards-and-drop-shadows).

**Fill the content area.** When a grid of cards holds only a few words each, make the cards bigger so they fill the space down towards the 376 pt line, and set the text at the larger body size that suits it (up to 14 pt, see [Text on slides](#text-on-slides)). Don't leave a small group of cards with a large empty area under it.

**Vary the layout across a deck.** Avoid the same layout on three or more slides in a row, such as three bulleted lists. Where the content allows, set one of them another way: a short list of separate points can become cards in thirds, one point per card. Keep the wording the same.

## Spacing

Use four steps of spacing. **The more closely two things are related, the smaller the gap between them.** Never leave a bigger gap inside a group than between groups.

| Step | Size | Use for |
|---|---|---|
| **Touching** | 0–3 pt | Items that read as one unit: a name and job title, a step number and step name |
| **Small** | 12 pt | A heading and its own text; the eyebrow and the title |
| **Gutter** | 15 pt | Between columns; an image or card and the text that belongs to it; above and below a divider; a headshot and the name beside it |
| **Section** | 30 pt | Between separate groups on the same slide |

**Fixed spacing set elsewhere:**

- Main content starts at about 82–111 pt, as on the matching template slide, and stops at 376 pt. The title follows the content (see [Title area](#title-area) and [Slide size and margins](#slide-size-and-margins)).
- **Between cards:** 12 pt, always, so each card's shadow stays clear of the next.
- **Inside cards:** about 9 pt padding.
- **After each paragraph:** 8 pt (see [Line spacing](#line-spacing)).

**Pin every element to another.** Each element should share an edge, a top or a baseline with at least one other element, so nothing floats. Text that sits beside other text lines up on its baseline: an intro line beside the title, a value beside its label.

## Lining up text

**Line text up by its visible edge, not by its text box.** The first letter of the eyebrow, title, body text and captions sits on the 30 pt margin, in line with the edges of photos and cards. Check this on the slide itself, not in the position boxes.

**Text box padding is 0 in the template,** so a text box placed at 30 pt shows its text at 30 pt. New text boxes in Google Slides are different: they come with 7.2 pt (0.1 in) of padding on the left and right and 3.6 pt (0.05 in) at the top and bottom. That pushes the text about 7 pt in from the margin, out of line with everything else.

When you add a text box, do one of these:

- **Copy an existing text box** from the template or the same slide, so it keeps 0 padding. This is the simplest way.
- **Set its padding to 0:** select the box, then Format options → Text fitting → Padding.
- **If the padding can't be changed** (some AI tools can't), move the box 7.2 pt left and 3.6 pt up so the text lands in the right place, then check the slide.

**Text sits at the top of its box.** Set the box's vertical alignment to top, so the text doesn't move when the box gets taller or shorter.

**Restyling an old deck:** old text boxes often have the default padding, or centred text. Check every text box against the margin, not only new ones.

**Bullet lists sit inside the margin.** The text box stays on the margin, and the list is indented within it, so the bullet is inside the margin and lines that wrap line up under the text, not under the bullet. A bullet never hangs out into the margin, even when that would line the text up with the title.

- **Copy the indent from the matching template slide,** or copy its bulleted text box. For example, slide 6 puts the bullet 18 pt in and the text 36 pt in; slide 17 puts the bullet 14 pt in and the text 25 pt in.
- **Where no template slide matches,** use slide 17's: in Google Slides (Format → Align & indent → Indentation options), left indent 0.875 cm with a hanging first line of 0.375 cm; through the Slides API, indentStart 24.8 pt and indentFirstLine 14.2 pt.

## Cards and drop shadows

**Cards** are white (#FFFFFF) rounded rectangles on the Off white background. Use them to hold one self-contained item: a person, a quote or a timeline icon.

- **Corner radius:** about 8 pt on every card, whatever its size. Small and large cards have the same corners (see below).
- **No outline.** The card is separated from the background by its colour and shadow only.
- **Padding:** about 9 pt between the card edge and its content.

**Drop shadow:** cards only. Never add one to photos, text or logos.

| Setting | Value |
|---|---|
| Colour | Black |
| Opacity | 5% |
| Angle | 90° |
| Distance | 2 px |
| Blur radius | 4 px |

The shadow should be barely noticeable. If you can see it clearly at normal viewing size, it's too strong.

**Keeping corners the same size.** Google Slides doesn't let you type a corner radius. It sets the corner as a share of the card's shorter side, so:

- **A new rounded rectangle has large corners,** about a sixth of its shorter side: around 25 pt on a typical card, three times too round.
- **Making a card bigger makes its corners bigger.** Making it longer in its longer direction doesn't change them.

So after adding or resizing a card, check its corners against a card from the template and drag the small yellow handle at the top left until they match. Copying a card of a similar size, then changing its width, is usually quicker than drawing a new one.

**Every White box is a card.** A White box on a slide always has the 8 pt corners and the card shadow. The White zone in a roadmap chart is the one exception (see [Charts and data](#charts-and-data)).

**Images with a White background** (logos, award badges, icons or flags saved on White) go inside a card, so their White edges read as the card rather than as a patch on the Off white background or a photo.

## Shapes

**Cards are the only box.** Whenever text, a person or an item needs something around it, use a card (see [Cards and drop shadows](#cards-and-drop-shadows)). Old decks often use other shapes. Replace them:

| Found | Replace with |
|---|---|
| Ovals, circles, hexagons, speech bubbles or other shapes holding text | A card with the same text |
| Boxes with square corners, an outline, or a fill other than White | A card |
| Bars or blocks that are only decoration, such as a Magenta bar beside a list | Nothing. Remove them; use space to group things |
| Small circles or shapes behind numbers or as bullets | Magenta numbers or bullets in the text |
| Arrows | The Magenta dashed arrow from [Charts and data](#charts-and-data), or nothing if the order is already clear |
| Lines between sections | Space, or one divider if it sets off a total (see [Dividers](#dividers)) |
| Borders or frames around photos | Nothing. Photos have no border |
| Clip art, or icons drawn from shapes | A Lucide icon, or nothing |

**Diagrams are the exception.** When the shape itself carries the meaning, such as a balance, a funnel, a cycle or overlapping circles, keep the diagram and restyle it:

- **Flat fills only:** Black or Mid grey for the structure, Magenta for the one part that matters most, and Yellow only with Black text on it. No outlines, gradients, shadows or 3D.
- **Magenta on one part, not the whole diagram.** A diagram filled with Magenta is decoration.
- **Labels** in Proxima Nova Bold, descriptions in Gelasio, at the sizes in [Text on slides](#text-on-slides).
- **Background shapes that group steps,** such as chevrons or bands behind the phases of a process: keep them, as White shapes on the Off white background, behind the text. No shadow; they aren't cards. Don't drop them, because they carry the structure of the process.

If it's not clear whether a shape is a diagram or a box, keep it as it is and flag it for a person to decide.

**Highlight boxes on photos.** When the old deck draws a box on a photo to point something out, such as a person or a line of text on a wall, keep it: a Magenta outline, 1.5 pt, no fill, with 8 pt rounded corners. Keep the same boxes the old deck had; don't add new ones.

## Title area

Every content slide has its title area in the top-left corner, starting at the 30 pt margin. The title is never centred or set smaller to fit. If a title is too long, shorten it or move the framing words into an eyebrow.

**The title follows the content.** The gap between the title and the content stays the same on every slide, so where the content starts decides where the title goes:

- **Content placed lower means the title drops down to follow it.** Never leave the title at the top with a large gap under it.
- **An eyebrow means the title drops down too.** The eyebrow sits above the title, and the title moves down to make room for it. The eyebrow doesn't squeeze in above a title that has stayed at the top.
- **Copy the gap from the matching template slide.** Measured from the top of the title's text box to the top of the content, it's about 55–64 pt on the template slides (55 pt on slide 17; 58–64 pt on slides 6, 9, 14, 15 and 16). Where no template slide matches, use 60 pt.
- **The highest the title area goes:** the top of the eyebrow's text box (or the title's, with no eyebrow) at about 18–26 pt. If the content starts so high that the title would go above that, move the content down instead.

**Positions** are for text boxes with 0 padding (see [Lining up text](#lining-up-text)):

| | Top of the text box |
|---|---|
| Title | about 60 pt above the top of the content, as on the matching template slide |
| Eyebrow | about 27 pt above the top of the title's text box |
| Title beside a full-height photo or logo wall (Workshop photos, Logo wall) | 26 pt, level with the top of the picture |

On a typical slide with content starting at about 111 pt, that puts the title's text box at about 50 pt, and an eyebrow at about 23 pt. Without an eyebrow, the title stays at about 50 pt: it doesn't move up into the eyebrow's place.

**Eyebrow (optional):** a short label above the title, such as "Case study", "The roadmap" or "Top-line estimates".

- Proxima Nova Bold, 12 pt, Dark grey (#2D2D2C).

Use an eyebrow when:

- **the title is getting too wordy.** Move the framing words into the eyebrow so the title stays short.
- **content continues across slides.** Repeat the same eyebrow on each slide in the run, so they read as one section (for example, two slides of "Founders & Managing Partners").
- **the matching template slide has one.**

Otherwise, leave it out.

**Title:**

- Proxima Nova Bold, 28 pt, Black (#1B1212).
- Sentence case, no full stop.
- Words, not symbols: "Your team at WITHIN", not "Your team @ WITHIN". The same goes for +, / and arrows standing in for words. & is fine. When restyling, don't change a title yourself: suggest the new wording in the plan.
- One line on standard slides. In the title-plus-picture layout it can wrap onto up to four lines in columns 1–4.

**Confidential label (optional, covers only):** "Confidential" top left, with the top of its text box at about 26 pt: Proxima Nova Bold 12 pt. White on dark photos and Magenta, Black on light photos. Use it when the deck contains pricing or client information.

**Intro line (optional):** a sentence or two that frames the slide can sit to the right of the title, starting at column 4 (199 pt). Set it in Gelasio 10 pt, with its first line on the title's baseline.

**Main content starts at about 82–111 pt** from the top, as on the matching template slide, whatever is underneath. The title area moves with it (see above).

## Footer

The footer sits in the strip below 376 pt. It has two parts, both in Gelasio Regular.

**Copyright line:** on every slide.

- Text: `© WITHIN LTD. 2026, All Rights Reserved.` Update the year each January.
- 5 pt, left-aligned at the 30 pt margin, top of the text at about 387 pt.
- Black (#1B1212) on light backgrounds and light photos; White on dark photos and Magenta. It must stay readable, so check it against the photo behind it.

**Page number:** every slide except the cover and the closing slide.

- 6 pt, Dark grey, right-aligned to the 690 pt margin, on the same line as the copyright.

Nothing else goes in the footer: no logo, client name or date.

**Restyling:** delete the old deck's footer and copy the template's copyright line and page number in their place. Don't restyle the old ones, because they keep their old size and position.

## Text on slides

Proxima Nova Bold is used for headings and labels. Gelasio is used for everything you read.

| Role | Font | Size | Colour | Example |
|---|---|---|---|---|
| Cover title | Proxima Nova Bold | 72 pt (60 pt if long or on the brush stroke; 44 pt only for a title that won't fit on two lines at 60 pt) | White or Magenta | "Introducing WITHIN" |
| Cover subtitle on the brush stroke | Proxima Nova Bold | 18 pt | White | "Towards a co-created solution" |
| Cover date | Gelasio Regular | 9 pt | White | "10th November 2026" |
| Closing title | Proxima Nova Bold | 33 pt, top left in columns 1–5 | White | "We'd love to work with you!" |
| Slide title | Proxima Nova Bold | 28 pt | Black | "What we heard from you" |
| Subheading | Proxima Nova Bold | 16 pt | Black | "The challenge", "Impact" |
| Name on a card | Proxima Nova Bold | 14 pt | Magenta | "Phil Burgess" |
| Eyebrow | Proxima Nova Bold | 12 pt | Dark grey | "Case study" |
| Section heading in a column | Proxima Nova Bold | 11 pt | Black | "1. Discovery, design & co-creation" |
| Step number | Proxima Nova Bold | 18 pt | Magenta | "1." "2." "3." |
| Small label | Proxima Nova Bold | 8–10 pt | Black or Dark grey | Timeline steps, month names |
| Cover subtitle / lead paragraph | Gelasio Regular | 15 pt | Black or Dark grey | "Creating inspiring team behaviours…" |
| Quote | Gelasio Italic | 13 pt | Dark grey, key line in Magenta | Client testimonial |
| Body text | Gelasio Regular | 8–14 pt (see below) | Black | Bullets, bios |
| Chart and timeline labels | Gelasio Regular | 9 pt | Black | Roadmap row names |
| Caption / job title | Gelasio Regular | 8 pt | Dark grey | "Founder & Managing Partner" |

**Body size depends on how much text the slide holds:**

- **14 pt:** up to 5 short points, one line each.
- **12 pt:** up to 8 points, or a single full-width list.
- **10 pt:** text split into three columns, or bios.
- **8 pt:** dense reference detail only, such as pricing breakdowns or timeline step descriptions.

**Never go below 8 pt** for anything except the footer.

**Too much text for 10 pt:** if a slide's text would only fit at 8 pt and it isn't reference detail, split it across two slides rather than set it small. When restyling, suggest the split in the plan and wait for a yes.

**Emphasis:** set key terms in Gelasio Bold, in the same colour as the text around them. Bold a few words per paragraph at most, never whole sentences. Don't use Magenta or italics for emphasis in body text; italics are for quotes. See [typography.md → Rules](../01-foundations/typography.md#rules).

**Restyling: keep the old deck's emphasis.** Words the old deck picked out, in bold, colour, underline or a highlight, keep their emphasis as Gelasio Bold. Losing it changes what the slide says.

### Decks in German

WITHIN writes some decks in German. The design rules stay the same; these writing rules change.

- **One language per deck.** Write a German deck in German throughout. English names WITHIN uses as they are, such as module titles ("Knowing your impact") and award names, stay in English.
- **du or Sie:** follow how WITHIN speaks to that client; recent decks use du and ihr. Never mix the two in one deck. If it isn't clear, ask.
- **Gender-neutral wording:** a neutral word where there is one (Teilnehmende, Mitarbeitende), otherwise the colon form (Kolleg:innen, jede:r).
- **Capitals:** titles are in sentence case, with nouns capitalised as German requires ("Was wir von euch gehört haben").
- **Quotation marks:** „…“, not "…" or ‘…’.
- **Numbers and money:** a full stop for thousands, a comma for decimals and a space before € and %: 3.900 €, 2,5 Tage, 70 %. Abbreviations have a space inside: z. B., u. a.
- **Length:** German runs about a third longer than English. Treat the text limits in [slide-types.md](slide-types.md) as the space available: if a German slide overflows, cut or split it. Google Slides doesn't break long words, so rephrase if a compound word runs past its column.
- **Fixed labels** from the template, as WITHIN's German decks already use them. The copyright line stays in English.

| English | German |
|---|---|
| Photos | Fotos |
| Designed and facilitated by WITHIN | Gestaltet und moderiert von WITHIN |
| Case study | Fallstudie |
| The challenge | Die Herausforderung |
| What we did | Was wir gemacht haben |
| How we sustained change | Wie die Veränderung hält |
| The team you'd be working with | Euer Team bei WITHIN (with Sie: Ihr Team bei WITHIN) |
| Investment | Investition |

### Line spacing

Set these in Google Slides under Format → Line & paragraph spacing → Custom spacing.

| Text | Line spacing | Space after each paragraph |
|---|---|---|
| Titles and headings (Proxima Nova Bold) | 0.8 | None |
| Body text, lists and quotes (Gelasio) | 1.15 | 8 pt |

**Outside Google Slides** (CSS, Figma and other tools), set line height from the font size instead. Google Slides multiplies its line spacing by the font's own line height, so 0.8 comes out at about **0.96 × the font size** for Proxima Nova Bold and 1.15 at about **1.4 × the font size** for Gelasio.

**Cover titles inside the brush stroke** can be set tighter than 0.8 so they fit within the band.

**Don't squeeze spacing to fit more in.** If the text doesn't fit, change the layout, cut words or move to a smaller body size from the table above.

## Using colour on slides

### Backgrounds

- **Off white (#F0F1EC):** every content slide. Don't use plain White as a slide background; White is for cards.
- **Magenta (#FF1493), full bleed:** cover only.
- **Black-and-white photo, full bleed:** cover and closing slides.

### Text

- **Black (#1B1212):** titles, headings and body text on Off white.
- **Dark grey (#2D2D2C):** secondary text only, such as eyebrows, captions, job titles, page numbers and chart legends, plus quotes on White cards. On slides, Dark grey on Off white is allowed for this small secondary text. That's an exception to the website rule, which removes the pairing.
- **White:** text on photos and on Magenta.
- **On Magenta:** use Proxima Nova Bold headings in White or Black. The exceptions are cover slides, where Gelasio can be used on Magenta at 18 pt or larger, and the 9 pt cover date on the brush stroke.

Don't use any other grey for text.

### Magenta accent

Magenta draws the eye. Use it for two jobs only, never as decoration:

- **to highlight** the one or two things per area that matter most
- **to mark out a group** of text so it reads as one unit, such as the credit lines under a photo caption

Typical uses:

- **Names** on people cards.
- **Step numbers** and progress arrows in timelines.
- **The key line of a quote.**
- **Key labels** next to figures, such as "Fees".
- **Photo credits**: the "Designed and facilitated by WITHIN" line and the date (see [Images on slides](#images-on-slides)).
- **Key sessions and joint activity** in charts.
- **Cover titles** on light photos.
- **The Magenta brush stroke.**

If more than about a fifth of the text on a slide is Magenta, it has stopped highlighting anything.

**Bullets:** use Magenta bullets when nothing else on the slide is Magenta. If the slide already uses Magenta (names, numbers, headings, key labels), use Black bullets so the accent isn't diluted. One focal point per slide: Magenta headings and Magenta bullets together is two.

**Every content slide has a Magenta accent.** Template slides have one built in. On any other slide, and especially text-heavy ones, choose one kind of element from this list, the first that fits, and make it Magenta:

| If the slide has | Make Magenta |
|---|---|
| Numbered steps, stages or an agenda | The numbers |
| Cards with a name or label at the top | The names or labels |
| A quote | The key line |
| Key figures, such as "3.2x" or a price | The figures, or the labels next to them |
| Two to four headings side by side, such as columns | The headings |
| A plain bulleted list | The bullets |

Only one kind per slide, so the accent still highlights. A slide with only a title and one short statement, or only a photo, can go without; don't add Magenta for the sake of it.

### Secondary colours

- **Mid grey (#DFDCD1):** thin divider lines and chart gridlines (0.375–0.75 pt, see [Charts and data](#charts-and-data)) and background bands in charts, such as holiday periods. Not for text.
- **Green (#1AEA7B) and Blue (#61B5FF):** to group items by department, for example names from a different team, as text on White cards. Use them sparingly, about once per deck. Both fail contrast, so keep them to short labels such as names, never running text (see [colours.md](../01-foundations/colours.md#slides-only)).
- **Blue (#61B5FF) in charts:** for activity that belongs to the client rather than WITHIN.
- **Yellow (#FFFC5D):** diagrams and illustrations only, as a fill with Black text on it. Not for text or backgrounds. Never use a Yellow shape on its own on Off white or White, because it almost disappears.

## Logo placement

The logo goes on the **cover and the closing slide only**. Content slides don't carry it; the copyright line does that job.

- **Position:** bottom left, with its left edge on the 30 pt margin and its bottom edge at about 370 pt, just above the footer strip.
- **Size:** 1.97 × 0.95 cm (about 56 × 27 pt). This is also the **minimum size**. Never use the logo smaller than this.
- **Clear space:** leave at least the height of the logo (0.95 cm) empty on every side. The copyright line below it is the one exception.
- **Version:**
  - **White** on photos and on Magenta. This includes cover photos.
  - **Full colour** on Off white, and on a photo only where it's very light behind the logo.
  - Check the logo can be read against the part of the photo it sits on. If it gets lost, switch it to White.
- Never stretch the logo or add a drop shadow, outline or other effect.

## Images on slides

**All photos:** square corners, no drop shadow, border or effect. Crop to fit the space; never stretch or squash a photo.

**Screenshots of the work** (decks, documents, outputs) are the exception: give them the same 8 pt rounded corners as cards, so they read as objects placed on the slide.

### Fitting photos into a restyled deck

Old decks place photos wherever they fit. When restyling, move each photo into one of the layouts below, so photos sit in the same few places across every deck.

| The slide has | Use |
|---|---|
| A cover or closing photo | Full bleed (see [Cover and closing photos](#cover-and-closing-photos)) |
| A title and one photo, or a title and up to four | Title in columns 1–4, photos in columns 5–12 (see [Workshop and event photos](#workshop-and-event-photos)). This also suits photos of materials, such as a notebook or a poster |
| Three images, each with text underneath | One per third (see [Case study images](#case-study-images)) |
| People | Headshots (see [People photos](#people-photos-headshots)) |

**Fill the frame.** Each photo fills its whole space, edge to edge. Crop it to fit; never leave bands of background around it, and never stretch it.

- **Crop with care.** Keep faces, hands and the thing the photo is about inside the frame. Don't crop through a face.
- **Remove borders,** including White borders that are part of the photo file. Crop them off.
- **Low-resolution photos:** if filling the space would make a photo blurry, use a smaller layout, such as one cell of the 2 × 2 grid, and flag it so someone can find a better copy.

**Colour:** cover and closing photos and headshots are black and white; workshop and event photos are full colour (see [imagery.md](../01-foundations/imagery.md)). If a photo is the wrong one, change it in Google Slides: select it, then Format options → Recolour.

### Cover and closing photos

- Full bleed (see [Slide size and margins](#slide-size-and-margins)).
- **Cover text always sits on the left,** left-aligned from the 30 pt margin, whatever the photo. If the photo clashes with the text, change or crop the photo, not the text position.
- **Black and white** by default: a session photo on the cover, a general place on the closing slide.
- **Full colour** or **Magenta duotone** when a metaphor image has been chosen for that client's deck, one that speaks to their brief.
- **Closing slide layout:** the closing message top left, in the title position, in Proxima Nova Bold 33 pt White and kept within columns 1–5 (30–296 pt) so the lines stay short. The WITHIN contacts sit top right, starting at columns 7 and 10 (367.5 and 536 pt): name in Proxima Nova Bold 11 pt, email underneath in Gelasio 12 pt, underlined, both White. The website address goes bottom right in Gelasio 12 pt, underlined, right-aligned to 690 pt, and the logo bottom left.
- How to choose them, and the duotone treatment: [imagery.md → Photography: cover images](../01-foundations/imagery.md#photography-cover-images).

### Workshop and event photos

- **Full colour**, so the energy of the session comes through.
- Fill **columns 5–12** (255–690 pt), from about 29 pt (level with the top of the title) down to the 376 pt bottom edge.
- Use one large photo, or a **2 × 2 grid** with 15 pt gaps.
- The title sits in columns 1–4, with the caption at the bottom of those columns.

**Photo caption:** bottom-left in columns 1–4, with its last line level with the bottom of the photo.

- **"Photos"** label in Proxima Nova Bold 9 pt, Black, followed by the event name in Gelasio Regular 9 pt, Black.
- **"Designed and facilitated by WITHIN"** and the date below it in Gelasio Regular 8 pt, Magenta.

### People photos (headshots)

- **Black and white**, cropped square, head and shoulders.
- Every headshot on a slide is the same size, and they line up along the top.
- **In a card:** 153 pt square, below the name and job title. The card wraps the headshot with the same padding on each side (about 8.5 pt), so it's about 170 pt wide. Cards sit side by side in a row from the left margin, 12 pt apart; they don't need to fill the thirds.
- **Beside a bio:** about 96 pt square with no card, the name and job title to its right and the bio underneath. Each person takes one third.

### Case study images

- One image per third (columns 1–4, 5–8, 9–12), about 208 pt wide.
- Tops line up on the main content line (about 104 pt), with a subheading and text underneath. Leave at least the 15 pt gutter between the bottom of an image and its subheading, the same in every third.
- Use the client's logo in the first third, on the brush stroke and centred within its paint, then visuals from the work, such as screenshots of outputs. Screenshots have 8 pt rounded corners, like cards.
- **A slide of example outputs with no text** (such as one split off from a case study): lead with the screenshots, in a row across the thirds on the content line, and put the client logo on its brush stroke below them, in the first third. Don't set the logo on its own above the images with empty space beside it.

## Brush stroke

The brush stroke is WITHIN's signature graphic. Use it where it does a job, never as decoration. The general rules are in [imagery.md → Brand graphics: brushes](../01-foundations/imagery.md#brand-graphics-brushes).

- **Colour:** Magenta by default. Use the Off white stroke on a Magenta, Black, Dark grey or dark photo background. Never recolour a stroke yourself.
- **Shape:** use one of the supplied stroke files in [assets/graphics/](../assets/graphics/). You can flip or mirror a stroke for variety. You can also stretch or condense it to frame its content, as long as it still reads as a brush stroke.
- **Framing:** when a stroke frames text or a logo, everything sits fully inside the solid paint, never on the ragged edge. Leave the same space on every side that doesn't run off the slide, at least 24 pt, measured from the solid paint to the letters (cap height and baseline), not to the text box. Each stroke file has a ragged edge of a different depth (the bottom edge of `brush-stroke-magenta-01` is much deeper than its top), so check the space by eye. If a stroke can't frame the content evenly even when stretched, try the other stroke file.
- **Bleed:** the stroke may run off **one edge** of the slide, never two. Where it runs off, the solid paint meets the edge flush: move or stretch the stroke so its ragged end sits fully outside the slide. The corner label (use 4) is the one exception: it crosses a corner.
- **One per slide.** Two strokes can overlap only when they read as a single shape, as on a logo wall.

**There are four uses.** They're described with the Magenta stroke. On the Off white stroke, swap the White text and logos for the colours under "On the stroke" below.

1. **Cover title band.** Runs off the left edge and ends the same distance past the content as the space above and below it (see Framing), around the vertical middle of the slide. A short title gives a short band. Size the band to the text: only as tall as the text plus the framing space, with the text centred top to bottom in the paint. Make the title's text box as wide as the band allows, so the title wraps onto as few lines as it can. The band shouldn't cover the photo's subject; if it would, shorten the text (subtitle and date only, other lines go) or use a shorter stroke. Everything on it starts on the 30 pt margin, in White:
   - title in Proxima Nova Bold: 60 pt, on one or two lines; drop to 44 pt only when a longer title, such as a client and project name, won't fit on two lines at 60 pt
   - optional subtitle in Proxima Nova Bold 18 pt
   - optional date in Gelasio Regular 9 pt, written in full, for example "10th November 2026"
2. **Behind a client logo** on case study slides. Sized to fill one third, top on the content line (about 104 pt), with the logo in White.
3. **Behind a logo wall.** Two strokes turned to run vertically, overlapping so that they read as one large stroke, filling the right half of the slide (from about 330 pt to the 690 pt margin), with two columns of White logos centred on them. Let them end at different lengths so the bottom edge stays ragged. They bleed off the top or the bottom, not both. Keep the last logo at least 24 pt from the end of the paint; stretch the stroke or use fewer logos if it doesn't fit.
4. **Corner label** on a cover. A short stroke, condensed to fit the label with even space around it, set diagonally across the top-right corner so that no corner of the stroke pokes back into the slide, carrying a one- or two-word status such as "Adapted scope". Text in Proxima Nova Bold 12 pt, White, capitals, following the angle of the stroke. When restyling, a status label on the old cover (such as "Updated document" in a corner) becomes this corner label, copied from the template's cover.

**On the stroke:** Proxima Nova Bold text and logos only, plus the cover date. No body text, no italics.

- **Magenta stroke:** White text, White logos.
- **Off white stroke:** Black or Magenta text; Full colour, Black or Magenta logos.

## Charts and data

There are two chart patterns: the **week-by-week plan** and the **roadmap (Gantt) chart**. Both use the same marks, so a reader learns the code once.

### Shared marks

| Mark | Style | Means |
|---|---|---|
| Dashed arrow | Magenta, 0.75 pt, dashed, ending in a small filled triangle | Progress over time: stages moving forward, or work that carries on past the edge of the chart |
| Bar | Magenta, 11 pt tall, corners rounded about 2 pt | Joint activity (WITHIN with the client) |
| Bar | Blue, 11 pt tall, corners rounded about 2 pt | Activity owned by the client, such as a decision |
| Diamond | Magenta, about 14 pt | A key session or milestone |
| Band | Mid grey, corners rounded about 4 pt, from the top row line to the bottom one | A period when nothing happens, such as holidays |
| Zone | White block, square corners, from just above the time labels to the bottom row line, so it frames them | The period that matters most, such as the launch quarter. Label it in Proxima Nova Bold 9 pt Magenta, centred above the zone, with a dashed arrow between the label and the zone. Use White blocks to mark out different zones |
| Lines | Mid grey. Columns solid, 0.5 pt; rows finely dashed, 0.375 pt, so they stay subtle; with a line above the first row as well as under every row. Inside a White zone, column lines switch to Off white so they stay subtle | Structure only |

### Week-by-week plan

- **Columns:** one per week, using the sixths of the grid (30, 142.5, 255, 367.5, 480, 592.5 pt), split by 0.75 pt Mid grey lines from the content line down to the bottom edge.
- **Week label:** Proxima Nova Bold 12 pt, Black, at the top of each column.
- **Progress arrow:** dashed Magenta, under the week labels, one arrow per stage.
- **Stage:** number in Proxima Nova Bold 18 pt Magenta, name underneath in Proxima Nova Bold 8 pt Black.
- **Icon card:** a White card 47 pt tall holding one line icon. Use icons where you can; a photo can stand in for the key event, such as the workshop day. The photo fills the whole card, cropped to the card's shape with its 8 pt corners; never a circle or a small photo inside the card. A stage that runs over two weeks gets one card across both columns.
- **Choosing icons:** each icon shows what happens in its stage (a conversation for interviews, a screen or document for a platform), not a general idea such as a rocket or a gear. If no Lucide icon fits, ask. Every icon on the slide has the same 1.5 stroke; don't keep an icon from the old deck next to Lucide ones.
- **Icons:** take them from [Lucide](https://lucide.dev), the same set as the WITHIN website, so slides and web share one icon style. On lucide.dev, set the colour to Black (#1B1212) and the stroke width to 1.5, then download a PNG at 2× size or larger. Google Slides can't import SVG files. For anything other than Slides, use the ready-styled SVGs in [assets/icons/lucide/](../assets/icons/lucide/). Don't mix in icons from other sets.
- **Description:** Gelasio 8 pt, Black, below the card.

### Roadmap (Gantt) chart

- **Row labels** in columns 1–3 (30–209 pt), Gelasio 9 pt Black. Start the key row's label with a word in Gelasio Bold, such as "Launch:".
- **Time columns** fill the rest of the width to 690 pt, all equal widths. Labels in Proxima Nova Bold 10 pt Dark grey, centred over each column, just above the top row line.
- **Rows** are about 21.6 pt tall, one item per row, in date order.
- **Legend** along the bottom, ending at the 376 pt line and starting where the time columns start: Gelasio 8 pt Dark grey, with a small swatch of each mark. Include every mark used on the chart.
- **Caveat line** (optional), such as "Indicative · to agree together in co-design": bottom-left, in the same style as the legend.

### Tables

For a grid of text, such as a list of numbered parts with descriptions, or stages with "What?" and "Why?" rows.

- **A line along the top, and lines between rows,** Mid grey, 0.5 pt, running the full width of the table. The top line sits above the first row, so the table has a clear start under the title. No column lines, no line under the last row and no side lines: the columns are held by the grid and the gutters.
- **Space around lines:** at least 9 pt between a line and the text above and below it. Text never touches a line.
- **No fills:** no grey or coloured header column, and no White cells. The table sits on the Off white background.
- **Row labels and column headings** in Proxima Nova Bold, the rest in Gelasio, at the body size the amount of text allows (see [Text on slides](#text-on-slides)). Numbers in the first column can be the slide's Magenta accent.

## Dividers

- **Purpose:** use a divider only to set a total or conclusion apart from the detail above it, such as fees or total investment. Separate ordinary sections with space, not lines.
- **Style:** Mid grey, 0.75 pt, solid, horizontal.
- **Width:** full width, margin to margin (30–690 pt), even when the content above is split into columns.
- **Spacing:** equal space above and below, at least 15 pt (the grid gutter).
- **One per slide.** The column lines in charts and timelines don't count (see [Charts and data](#charts-and-data)).

## Things to avoid

A quick check before a deck goes out. Most of these repeat rules above.

**Text**

- Any font or weight other than **Proxima Nova Bold** and **Gelasio Regular / Italic / Bold**. Gelasio Bold is for emphasis only. No Extrabold, Semibold or Light.
- Magenta or italics to emphasise words in body text. Use Gelasio Bold instead (see [Text on slides](#text-on-slides)). Italics are only for quotes.
- Text smaller than 8 pt, other than the footer. Long text set at 8 pt to make it fit: split the slide instead.
- Symbols in place of words in titles, such as @ or +.
- Losing the emphasis the old deck had on key words when restyling.
- US spelling. Use UK English throughout ("behaviours", "organisation", "programme"). The exceptions are a client's own words, such as a quote or a phrase they coined, which keep their spelling. German decks follow [Decks in German](#decks-in-german).
- Mixing du and Sie, or English and German, in one deck.
- Squeezing line spacing to fit more in. Change the layout or cut words instead.

**Colour**

- Plain White slide backgrounds. White is for cards and zones.
- Any grey for text other than Dark grey.
- Magenta as decoration, or on more than about a fifth of the text.
- Content slides with no Magenta accent at all (see [Magenta accent](#magenta-accent)).
- Two kinds of Magenta on one slide, such as Magenta headings with Magenta bullets.
- Yellow anywhere except as a diagram fill with Black text on it.

**Images and graphics**

- Photos that don't fill their space, with bands of background or a border around them.
- Stretching or squashing photos or the logo. A brush stroke may be stretched only to frame its content (see [Brush stroke](#brush-stroke)).
- Shadows, borders or effects on photos, text or logos.
- Ovals, circles or square-cornered boxes holding text. Use cards (see [Shapes](#shapes)).
- Cards with large or uneven corners, or White boxes with square corners. Every card's corners are about 8 pt (see [Cards and drop shadows](#cards-and-drop-shadows)).
- Logos or badges with a White background sitting straight on Off white or a photo. Put them in a card.
- Column lines, outer frames or filled cells in tables, or a table with no line along its top (see [Tables](#tables)).
- A cover brush stroke that hides most of the photo.
- The logo on content slides, or smaller than 1.97 × 0.95 cm.
- The brush stroke bleeding off more than one edge (except the corner label).

**Layout**

- Content outside the 30 pt margins or below 376 pt. Full-bleed photos and the brush stroke are the exceptions.
- Text that sits in from the margin because of text box padding (see [Lining up text](#lining-up-text)).
- Titles that change size or left edge from slide to slide.
- A title left at the top with a bigger gap above the content than the template has, or an eyebrow squeezed in above a title that hasn't moved down. The title follows the content (see [Title area](#title-area)).
- Bullets hanging into the margin (see [Lining up text](#lining-up-text)).
- A large empty area on one side of a slide, such as two team cards with nothing beside them. Move related text into the space, or use a layout that fills it.
- The same layout on three or more slides in a row.
- Leftover objects sitting off the edge of the canvas.
