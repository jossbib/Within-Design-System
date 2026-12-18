# AI prompts

Ready-made prompts for restyling, planning and writing on-brand decks with AI tools.

> **Status: complete (first version), testing in progress.** WITHIN uses Claude, so the main workflow below is set up for Claude. The rules and prompts are plain Markdown and work in any chat-based AI tool; see [Using other AI tools](#using-other-ai-tools). Testing round 1 (December 2026) showed that restyling a copy of an existing deck works better than rebuilding it, so restyling now has its own workflow. Anything the AI gets wrong goes into [Lessons learned](#lessons-learned).

## How to use these prompts

AI can help with two jobs:

- **Restyle an existing deck.** With Google Drive connected, Claude can edit a copy of a deck in Google Slides and bring fonts, colours, shapes, spacing and photo placement in line with the rules. Use this for old decks and for newer decks that have drifted from the template. See [Restyling a deck](#restyling-a-deck).
- **Plan and write a new deck.** The AI plans the deck and writes the words; a person builds it from the slides template. Slides an AI tool designs from scratch (a .pptx file, or a tool like Gamma) skip the template's layouts, and that's where decks drift off brand. See [Make a deck in Claude](#make-a-deck-in-claude).

### Set up the Claude project (once)

The brand owner does this once. After that, nobody needs to find, download or attach files.

1. In Claude, create a project called "WITHIN decks".
2. In the project's files, add files from GitHub: connect GitHub if asked, choose the Within-Design-System repository, and select [slide-types.md](slide-types.md), [layout-rules.md](layout-rules.md), [typography.md](../01-foundations/typography.md), [colours.md](../01-foundations/colours.md) and [imagery.md](../01-foundations/imagery.md).
3. In the project's instructions, paste the [WITHIN context brief](#within-context-brief), then the [starter prompt](#starter-prompt) underneath it, without the starter prompt's last line ("Reply Ready...").
4. Share the project with the team.

**When the rules change on GitHub,** the project picks up the new version by itself, so there's nothing to sync or upload. To check, start a chat in the project and ask Claude to quote a section that has just changed. The prompts on this page aren't in the project's files: copy them from here each time, so you always paste the latest version.

**To restyle decks,** each person also connects Google Drive to their own Claude account once, in Claude's settings under Connectors. Without it, Claude can't open or edit a deck.

### Make a deck in Claude

1. **Open the WITHIN decks project and start a new chat.** The rules and starter prompt are already loaded.
2. **Plan the deck.** Give it the brief and ask for an outline with a slide type for each slide ([Plan a deck](#plan-a-deck)).
3. **Write the text.** Ask it to write each slide to the text limits ([Write the slide text](#write-the-slide-text)).
4. **Build.** Make a copy of the [slides template](https://docs.google.com/presentation/d/12cLMgwcRBp7VKIyOsD7nw_SfdtX-6VomW4JtgKs-3xc/edit), keep the slides you need in the order of the outline, delete the rest and paste in the text. Don't start from an old deck.
5. **Check.** Download the deck as a PDF, attach it, and ask the AI to flag anything that breaks the rules ([Check a finished deck](#check-a-finished-deck)). Then look at it yourself.
6. **Report what went wrong.** If the AI made a mistake you had to correct, tell the brand owner so it can go into [Lessons learned](#lessons-learned).

**How to read the prompts:**

- Copy everything inside the grey box.
- Replace anything in `[square brackets]` with your own details. Delete any line you don't need.
- Prompts work best one at a time, in the same chat, in the order below.

### Using other AI tools

The same files and prompts work in ChatGPT, Gemini, Copilot or any other chat-based AI tool. The only difference is step 1: instead of opening the Claude project, start a new chat, attach [slide-types.md](slide-types.md) and [layout-rules.md](layout-rules.md), and send the [WITHIN context brief](#within-context-brief) and the [starter prompt](#starter-prompt) together. Then carry on from step 2.

**Getting the files:** on GitHub, open the file and use the **Download raw file** button (top right of the file), then attach it to the chat. Or click **Raw**, select all, and paste it in.

**Projects in other tools (optional):** ChatGPT Projects and Gemini Gems work like the Claude project. Add the same five files, paste the context brief and starter prompt into the instructions, and re-upload the files whenever they change on GitHub.

## WITHIN context brief

Who WITHIN is and how it sounds, written by WITHIN. It gives the AI the background for planning and writing. In the Claude project, it's already in the instructions, above the starter prompt.

```
About WITHIN

WITHIN is a boutique leadership and organisational consultancy founded by three partners. We work with clients across the UK, US, Germany and Switzerland, at the intersection of leadership development, organisational transformation, culture change and capability building. We are a small, high-trust firm.

What we do
We work across these areas, often in combination:
- Leadership development
- Transformation programmes
- Culture change

Our approach
Our methodology is a mix of proprietary thinking and selective use of established models, always adapted to the specific client and context. We don't apply fixed frameworks mechanically; we use them as lenses that serve the work, not as a product to be delivered. Our approach is relationship based.

Our voice and tone
WITHIN's communication style can be summed up as challenging but warm. This means:
- We speak directly and honestly. We name what we see, including things that are uncomfortable.
- We do this from a place of genuine care, for the person, the team and the organisation.
- We are never harsh, superior or detached. Challenge always comes with humanity.
- We avoid corporate jargon and inflated language. We use plain, precise words.
- We are thoughtful and considered. We don't rush to conclusions or reach for easy answers.
- We bring rigour and evidence to our work, but wear it lightly. We don't lecture.

When writing on behalf of WITHIN:
- Use clear, direct sentences. Avoid excessive hedging or qualification.
- Favour concrete language over abstract ("leaders who listen", not "enhanced listening capabilities").
- Match warmth with substance. Don't sacrifice rigour for accessibility, or the other way round.
```

## Starter prompt

In the Claude project, this is already in the instructions, below the context brief. In other tools, send it first, with slide-types.md and layout-rules.md attached. It sets the rules for the rest of the chat.

```
You're helping me with presentations for WITHIN, a leadership development consultancy. Usually your job is the structure and the words, and I build the slides myself in WITHIN's Google Slides template. When I ask you to restyle a deck, you edit a copy of it in Google Slides, following the rules below.

You have two files, attached to this chat or in this project's files. Read both before answering:
- slide-types.md: the slide types in the template, what each is for and the text limits for each
- layout-rules.md: the brand rules for slides, including text sizes and things to avoid

Follow these rules throughout:
1. Use only the slide types in slide-types.md, named exactly as they are there, with the template slide number. If no type fits, say so; don't invent one.
2. Keep to each slide type's text limits. If content doesn't fit, split it over two slides or suggest a different type. Never suggest smaller text or tighter spacing.
3. One idea per slide.
4. Write in the deck's language, and never translate unless I ask. In English, use UK English ("behaviours", "organisation", "programme"), except in the client's own words, such as quotes or phrases they use, which keep their spelling. In German, follow "Decks in German" in layout-rules.md, using du or Sie as I tell you; if I haven't said, ask.
5. Sentence case for titles, headings and labels. No full stop at the end of a title or heading.
6. Titles: short, one line on standard slides. If a title gets wordy, move the framing words into an eyebrow.
7. Emphasis in body text is Gelasio Bold, a few words at most. Mark it with **double asterisks**. Never suggest Magenta or italics for emphasis.
8. Don't write the footer, page numbers or copyright line; the template has them.
9. Don't make up facts, figures, client names, quotes, results or prices. If you need something I haven't given you, write [TO CONFIRM: what's needed] and carry on.
10. Never generate images of people, cover images or brush strokes. For photos, tell me what kind of photo is needed and I'll choose one from WITHIN's own library.
11. Only edit a Google Slides deck when I've said it's a copy. Never edit the slides template.

Reply "Ready" and a one-line summary of the slide types you can use. Then wait for my brief.
```

## Restyling a deck

Use this to bring an existing deck in line with the brand: an old deck made before the template, or a newer one that has drifted. Claude edits a copy of the deck in Google Slides and keeps the content, so the deck still says what it said, in the brand's fonts, colours and layout.

**What it does well:** fonts, text sizes and colours, backgrounds, swapping off-brand shapes, and lining up text and photos to the margins and grid.

**What a person still does:** Claude can't upload or recolour images, and may not be able to crop them. It lists them at the end, with what each one needs, and leaves a labelled grey box wherever a photo is missing. Typical jobs:

- **Recolour** the cover photo to black and white: select it, then Format options → Recolour.
- **Swap in** Magenta duotone covers, headshots and new photos from WITHIN's Drive. To replace a photo, select it, then Replace image. To fill a grey box, insert the photo, crop it to the box's size and position, then delete the box.
- **Crop** any photo it couldn't: double-click the photo and drag the crop handles until it fills its space.

**You'll need:** Google Drive connected to Claude (see [Set up the Claude project](#set-up-the-claude-project-once)). Other AI tools can't edit Google Slides yet; in those, use [Move content from an old deck](#move-content-from-an-old-deck) instead.

### Steps

1. **Make a copy of the deck** in Google Slides (File → Make a copy) and add "restyled" to its name. Never restyle the original.
2. **Paste in the template slides.** Open the [slides template](https://docs.google.com/presentation/d/12cLMgwcRBp7VKIyOsD7nw_SfdtX-6VomW4JtgKs-3xc/edit), select all its slides in the left-hand panel and copy them. In your copy, click below the last slide and paste. If Google Slides asks, keep the original styles. Note which slide numbers they take up (for an 18-slide deck, 19–37). Claude uses them as a parts kit, copying text boxes, cards and positions from them, and deletes them when it's done.
3. **Send the prompt.** In the WITHIN decks project, start a new chat and send [Restyle a deck](#restyle-a-deck) with the link to the copy and the slide numbers of the template slides.
4. **Check its plan.** It lists each slide, the closest slide type and what it will change. Correct anything, then tell it to go ahead.
5. **Let it work.** If it stops part-way, reply "Carry on from slide [number]".
6. **Do the to-do list it gives you:** photos to add or recolour, and anything it couldn't fix. Make sure the template slides at the end have gone.
7. **Check.** Look through the deck yourself, then run [Check a finished deck](#check-a-finished-deck).

### Restyle a deck

```
Restyle this Google Slides deck to WITHIN's brand: [link to the copy]

It's a copy, so edit it directly. Use the slides template as your reference for how slides should look: https://docs.google.com/presentation/d/12cLMgwcRBp7VKIyOsD7nw_SfdtX-6VomW4JtgKs-3xc/edit (read it, never edit it).

I've added the template slides at the end of the deck (slides [X–Y]). Use them as your parts kit:
- Duplicate text boxes, cards, titles and eyebrows from them instead of creating new shapes, so padding and card corners stay correct.
- Copy their positions for the title area, footer and photo frames.
- When you resize a copied card, only make it longer or narrower in its longer direction; growing its shorter side makes the corners bigger.
- For text-only slides, you can duplicate the matching template slide and move the text onto it.
- Anything you copy across sits on an Off white background, and none of the template's own text is left on my slides.
- Don't include these slides in the plan, and delete them all when you've finished. This is the one time you delete slides without asking.

First, read every slide in my deck (slides 1 to [X − 1]) and look at each one as an image. Then reply with a plan, slide by slide:
- the closest slide type in slide-types.md and its template slide number, or "no match"
- what you'll change, in a few words
- anything to suggest, for me to say yes or no to:
  - slides to split: any slide whose text would only fit below 10 pt, or that puts a quote and case study images together. For each split, say how you'd share the content so neither slide is left with a large empty area
  - titles with symbols in place of words, such as @, with the wording you'd use instead
  - a short title with an awkward gap under it: framing words that could move into an eyebrow or intro line
  - three or more slides in a row with the same layout, and which one you'd set another way (for example, a list as cards)
Then wait for me to say go ahead.

When I say go, work through each slide in this order:
1. Text: only Proxima Nova Bold and Gelasio, at the sizes and colours in layout-rules.md. Place the title by the content, as in layout-rules.md (Title area): copy the gap between the title and the content from the matching template slide (about 60 pt from the top of the title's box to the top of the content). If the content starts lower, the title moves down with it; if there's an eyebrow, it sits above the title and the title moves down to make room. Never make a title smaller to fit. Bullet lists sit inside the margin, with the indent copied from the matching template slide (slide 17's where none matches). No bullet hangs into the margin. Main content starts where it does on the matching template slide, at about 100–111 pt. Keep the old deck's emphasis: words in bold, colour or a highlight become Gelasio Bold. Keep the wording exactly; don't trim or rewrite it.
2. Colour: set every slide's background to Off white, including slides with no template match and slides you add; White only for cards. Give every content slide a Magenta accent, using the table in layout-rules.md (Magenta accent), including text-heavy slides near the end of the deck. Only one kind of Magenta per slide: if headings or names are Magenta, bullets are Black.
3. Shapes: replace shapes using the table in layout-rules.md (Shapes). Ovals and other boxes holding text become cards; decoration goes. Every White box is a card with 8 pt corners. Quotes go in a card. Logos, badges and icons saved on a White background go in a card. Keep highlight boxes on photos (Magenta outline, 1.5 pt, 8 pt corners) and process shapes behind steps (White on Off white). Tables get a line along the top and lines between rows, nothing else, as in layout-rules.md (Tables). Keep and restyle diagrams, and flag any shape you're not sure about. Card corners must be about 8 pt: where possible, copy an existing card with the right corners and change only its width. If you can't set the corners, list every card you made or resized so I can fix them.
4. Layout: keep everything inside the 30 pt margins and above 376 pt. Line up text, cards and photos to the column grid, using the spacing steps. Line text up by its visible edge, as in layout-rules.md (Lining up text): new text boxes come with padding, so copy an existing text box instead, or move the box to make up for it.
5. Images: move each photo into one of the layouts in layout-rules.md (Fitting photos into a restyled deck), filling its frame without stretching. No borders on photos. On the cover, use the closest cover slide type: the brush stroke only as tall as the text plus its framing space, with the text centred in it and the photo's subject left visible; the White logo on a photo; and any status label from the old cover (such as "Updated document") as the template's corner label. In a week-by-week plan, choose Lucide icons that show what happens in each stage, and fill any photo card edge to edge.
   - To crop, try this: put a rectangle at the exact size and position of the frame with a unique label in it, replace it with the photo using centre crop (replaceAllShapesWithImage with CENTER_CROP and the photo's contentUrl), then delete the old photo.
   - If that doesn't work, scale the photo without stretching so it fits the frame's width, line it up with the frame's top and left edges, and list it for me to crop.
   - You can't recolour photos. List any that need to be black and white or Magenta duotone, such as the cover.
   - If a photo needs adding or replacing and you can't do it, leave a Mid grey rectangle the size of the frame, labelled with the photo needed (for example "Photo: workshop, full colour"), and list it.
6. Footer: delete the old deck's footer and copy the template's copyright line and page number in its place, at the template's size. The copyright line goes on every slide, and the page number on every slide except the cover and closing slide.

While you work:
- Where a slide matches a template slide type, copy that template slide's positions, sizes and gaps.
- Where cards hold only a few words, make them bigger to fill the space and the text bigger (up to 14 pt).
- Don't change the wording, facts, figures or slide order, and don't add or delete slides without asking.
- If text doesn't fit, tell me. Never shrink text or spacing to make it fit.
- After each slide, look at it as an image again and check: Off white background; no White box with square corners; one kind of Magenta; emphasis kept from the old deck; the same gap between the title and the content as the template; bullets inside the margin; no large empty area; nothing overflows or overlaps. Fix anything wrong, then look again.

When you've finished, give me:
- what you changed, one line per slide
- confirmation that the template slides are deleted and the deck has the same number of slides as before, plus any splits I agreed
- a to-do list for me: photos to upload or recolour (with what each needs), anything you couldn't do, and anything that needs a decision
- language to check: in English decks, US spelling in WITHIN's own words (not client quotes); in German decks, anything that breaks "Decks in German" in layout-rules.md, such as mixed du and Sie
```

## Building a deck

### Plan a deck

Use this once the AI has replied "Ready". The more of the brief you give it, the better the outline.

```
Here's the brief for a new deck.

Client: [client name]
Language: [English / German, with du or Sie]
What the deck is for: [e.g. a proposal for a leadership programme / an introduction to WITHIN]
Who will see it: [e.g. the HR director and the leadership team]
Length: about [number] slides
Deadline or date on the cover: [date]
Pricing: [one fixed fee / price ranges by phase / no pricing]
Team members to include: [names, or "none"]
Case studies to include: [names, or "suggest one from what I paste below"]

Background (brief, call notes, emails):
[paste here]

Plan the deck. Follow the section order in slide-types.md (Opening, Context, Approach and plan, Proof, Team, Investment, Close) and leave out sections this deck doesn't need. For each slide give:
- slide number
- slide type and template slide number
- the one idea the slide gets across, in a sentence
- anything I need to supply, such as a photo, logo or figure

Start with one cover and end with the closing slide. Then list any questions you need answered before writing the text.
```

### Change the outline

```
Change the outline:
[e.g. "Drop the roadmap; this is a four-week project." / "Add a second case study after slide 6." / "Move the team before the case study."]

Show the full updated outline in the same format.
```

## Writing slide text

### Write the slide text

Use this once you're happy with the outline.

```
Write the text for every slide in the outline. Use this format for each slide, so I can paste it straight into the template:

---
Slide [number]: [slide type] (template slide [number])
Eyebrow: [or "none"]
Title:
[then each text area the slide type has, labelled as in slide-types.md, e.g. "The challenge", "What we did", "Fees"]
Photo or logo needed: [description, or "none"]
Word check: [the slide type's text limits, and whether this slide is within them]
---

Keep to the text limits for each slide type. Count the bullets and words; don't guess. If a slide goes over, cut words first, then suggest splitting it.
```

### Trim a slide to fit

Use this when text doesn't fit once it's in the template.

```
Slide [number] doesn't fit. It's a [slide type] slide, and the [title / bullets / bio / quote] runs over.

Here's the text:
[paste]

Cut it to fit the text limits for that slide type in slide-types.md. Keep the meaning and the client's own words. Don't change any facts or figures. Show the new version and say how many words or bullets it now has.
```

### Move content from an old deck

To keep an old deck and bring it on brand, use [Restyling a deck](#restyling-a-deck) instead. Use this one when you want old content in a new deck built from the template, such as parts of an old proposal in a new one. It rewrites old slides into the current slide types.

```
Here's the text from slides in an old deck:
[paste the text, or attach the old deck as a PDF]

Rewrite it into the current slide types:
- Pick the best slide type for each part and say why in a few words.
- Keep the facts, figures and client quotes as they are.
- Fit each slide to its text limits; split or cut where needed.
- Change US spelling to UK English, except in client quotes and phrases.
- Flag anything that looks out of date, such as old dates, prices or job titles, as [TO CONFIRM].

Use the same slide format as before.
```

### Team bios

```
Here are the bios for [names]:
[paste]

Write them for a [Team bios / Team beside bios] slide. Keep to the word limit in slide-types.md, make all of them a similar length, and keep the same order as the team cards. Use the third person. Keep each person's job title exactly as I've given it.
```

### Case study

```
Here are my notes on a past project for [client]:
[paste]

Write a Case study slide and a Case study impact (quote) slide from them, following slide-types.md:
- Case study: the challenge (about 50 words), What we did and How we sustained change (up to 3 bullets each).
- Impact: use a real client quote from my notes, word for word. Suggest which line should be the key line in Magenta. If there's no quote in my notes, write [TO CONFIRM: client quote] and don't write one.
- Give the person's name and job title only if they're in my notes.
```

## Choosing images

**AI tools don't make WITHIN's images.** Photos of people come from WITHIN's own sessions, cover images are real photographs, and the brush stroke comes from the assets folder (see [imagery.md](../01-foundations/imagery.md)). Use AI to decide what kind of image a slide needs, not to make one.

### Find a cover image

Use this for the Cover: metaphor image slide, when one image could speak to the client's brief.

```
I'd like a metaphor image for the cover. Attached is imagery.md; read the "Photography: cover images" section.

The client's brief in a sentence: [e.g. "rebuilding trust in a leadership team after a merger"]

Suggest five ideas for a metaphor image. For each one give:
- the idea in a few words, and why it fits the brief
- three search terms for a licensed stock photo site
- whether it would work best in full colour or Magenta duotone, and whether the title would be White (dark photo) or Magenta (light photo)

Every idea must follow imagery.md: real photography, one clear idea, no recognisable faces or brands, and calm space on the left for the title.
```

### Choose icons for a week-by-week plan

```
Suggest one icon for each stage in the week-by-week plan. Use only icons from the Lucide set (lucide.dev) and give the exact Lucide icon name, such as "users" or "message-circle". Give two options per stage.
```

## Checking a finished deck

### Check a finished deck

Download the deck from Google Slides (File → Download → PDF document), then send this in the same chat, or a new chat with the starter prompt and files.

```
Here's the finished deck as a PDF. Check it against slide-types.md and layout-rules.md.

List every problem you find, slide by slide, with the rule it breaks. Look especially for:
- text over the limits for its slide type
- US spelling outside client quotes (English decks), or anything that breaks "Decks in German" in layout-rules.md, such as mixed du and Sie, the wrong quotation marks or number formats (German decks)
- titles that aren't sentence case or end with a full stop
- Magenta or italics used to emphasise body text
- Magenta used on more than about a fifth of the text on a slide
- content slides with no Magenta accent at all, or two kinds of Magenta on one slide (such as Magenta headings and Magenta bullets)
- slides with a White background instead of Off white
- ovals, circles or square-cornered boxes holding text, which should be cards, and White boxes with square corners
- logos or badges with a White background not sat in a card
- tables with column lines, frames or filled cells, or no line along the top
- bullets that hang into the margin
- titles left at the top with a large gap above the content, or eyebrows squeezed in above a title that hasn't moved down
- large empty areas, such as two team cards with nothing beside them
- the same layout on three or more slides in a row
- titles with symbols in place of words, such as @
- cards whose corners look larger than others in the deck
- photos that don't fill their space, have a border, or are in colour where they should be black and white
- more than one divider or brush stroke on a slide
- the logo on content slides
- text that sits in from the left margin, or titles that change size or left edge from slide to slide
- placeholder text left in from the template, or [TO CONFIRM] notes still in place
- facts or figures that differ between slides, such as prices, dates or names

Don't list things that are fine. If you're not sure whether something breaks a rule, list it as "to check" rather than as a problem. You can't see exact sizes in a PDF, so don't guess point sizes.
```

## Things AI should never do

These are already in the starter prompt. If an AI tool does any of them, correct it in the chat and report it for [Lessons learned](#lessons-learned).

- **Design slides from scratch,** as a .pptx, an image or in another tool. New decks are built from the slides template; existing decks are restyled in a copy.
- **Edit the original deck or the slides template.** Restyling is always done on a copy.
- **Change the wording, facts or slide order while restyling,** or add or delete slides without asking.
- **Invent a slide type** or rename one. Only the types in [slide-types.md](slide-types.md).
- **Make up content:** facts, figures, prices, results, client names, logos or quotes. Gaps are marked [TO CONFIRM].
- **Change a client's words,** including their spelling, in quotes or phrases they use.
- **Fix overflow by shrinking text or spacing.** Cut words, split the slide or change the slide type.
- **Use US spelling** in WITHIN's own words.
- **Translate a deck, or switch between du and Sie,** unless asked.
- **Use Magenta or italics for emphasis** in body text, or bold whole sentences.
- **Generate photos of people, cover images or brush strokes,** or suggest stock photos of people.
- **Suggest icons from any set other than Lucide.**
- **Suggest colours, fonts or graphics outside the brand,** such as a new colour or a different font to make something stand out.

## Lessons learned

A running list of fixes, added whenever an AI tool gets something wrong. When a lesson keeps coming up, add it to the starter prompt as well.

| Date | Tool | What went wrong | Fix |
|---|---|---|---|
| Dec 2026, round 1 | Claude with Google Slides | Rebuilding an old deck (from a PDF) into a copy of the template used only about five slide types and fell back to plain text slides | Restyle a copy of the old deck instead: [Restyling a deck](#restyling-a-deck). Missing workshop slide types to be added to the template later |
| Dec 2026, round 1 | Claude with Google Slides | Eyebrows and text sat 7–9 pt in from the margin, out of line with photos and cards | New text boxes come with padding. [Lining up text](layout-rules.md#lining-up-text) in layout-rules.md |
| Dec 2026, round 1 | Claude with Google Slides | Titles sat at three different heights and some were shrunk to 22–26 pt to fit | The title area is fixed on every slide, and titles are never made smaller: [Title area](layout-rules.md#title-area) |
| Dec 2026, round 1 | Claude with Google Slides | Magenta faded out as the deck went on: no Magenta at all on the last 14 slides of one test | Every content slide has a Magenta accent, chosen from a table: [Magenta accent](layout-rules.md#magenta-accent) |
| Dec 2026, round 1 | Claude with Google Slides | Ovals, square boxes and decorative bars from the old deck were kept | Swap list for shapes, and a rule for diagrams: [Shapes](layout-rules.md#shapes) |
| Dec 2026, round 1 | Claude with Google Slides | New cards had corners of about 26 pt instead of 8 pt | Slides scales corners with card size. [Cards and drop shadows](layout-rules.md#cards-and-drop-shadows) |
| Dec 2026, round 1 | Claude with Google Slides | Photos stayed where the old deck had them, not filling their space, some with White borders | Fit each photo into a template layout and fill the frame: [Fitting photos into a restyled deck](layout-rules.md#fitting-photos-into-a-restyled-deck) |
| Dec 2026, round 1 | Claude with Google Slides | Couldn't upload images, recolour the cover to black and white, or (probably) crop | Claude leaves labelled grey boxes and a to-do list; a person recolours and crops ([Restyling a deck](#restyling-a-deck)) |
| Dec 2026, round 1 | Claude | No rules for German decks | [Decks in German](layout-rules.md#decks-in-german) in layout-rules.md |
| Dec 2026, round 2 | Claude with Google Slides | Slides with no template match, and quote slides, were left with White backgrounds | The prompt sets Off white on every slide and checks it after each one |
| Dec 2026, round 2 | Claude with Google Slides | Bold and highlighted words from the old deck lost their emphasis; one bio was trimmed | Keep the old deck's emphasis as Gelasio Bold, and the wording exactly: [Text on slides](layout-rules.md#text-on-slides) |
| Dec 2026, round 2 | Claude with Google Slides | Magenta headings with Magenta bullets on the same slide | One kind of Magenta per slide: [Magenta accent](layout-rules.md#magenta-accent) |
| Dec 2026, round 2 | Claude with Google Slides | The old footer was restyled and kept its larger size | Delete the old footer and copy the template's: [Footer](layout-rules.md#footer) |
| Dec 2026, round 2 | Claude with Google Slides | Tables got column lines and frames; one lost its gap between text and line | Lines between rows only: [Tables](layout-rules.md#tables) |
| Dec 2026, round 2 | Claude with Google Slides | Process shapes and highlight boxes on photos from the old deck were dropped | Keep them, restyled: [Shapes](layout-rules.md#shapes) |
| Dec 2026, round 2 | Claude with Google Slides | Cover brush stroke covered most of the photo; Black logo lost on a dark photo; "Updated document" label dropped | [Brush stroke](layout-rules.md#brush-stroke) use 1 and 4, and [Logo placement](layout-rules.md#logo-placement) |
| Dec 2026, round 2 | Claude with Google Slides | Very small text on dense quote slides, and quotes mixed with case study images | The plan suggests splits for a yes or no: [Restyle a deck](#restyle-a-deck) |
| Dec 2026, round 2 | Claude with Google Slides | Roadmap icons didn't match their stage, one icon had a heavier stroke, and a photo was circle-cropped | [Week-by-week plan](layout-rules.md#week-by-week-plan) |
| Dec 2026, round 2 | Claude with Google Slides | Titles and eyebrows came out closer to the template when the template slides were pasted into the deck as a parts kit | Pasting in the template slides is now a step in [Restyling a deck](#restyling-a-deck), and part of the prompt |
| Dec 2026, round 3 | Claude with Google Slides | Bullets hung out into the margin | Copy the indent from the matching template slide: [Lining up text](layout-rules.md#lining-up-text) |
| Dec 2026, round 3 | Claude with Google Slides | Titles stayed at the top while the content started lower, leaving a large gap; the old rule fixed the title's position | The title follows the content, at the template's gap: [Title area](layout-rules.md#title-area) |
| Dec 2026, round 3 | Claude with Google Slides | Tables had no clear top edge | A line along the top of every table: [Tables](layout-rules.md#tables) |
| Dec 2026, round 3 | Claude with Google Slides | A split left two team cards with half the slide empty; an outputs slide set the logo alone above the images | Share content across splits; two team cards get text beside them; outputs lead with the images: [slide-types.md](slide-types.md) |
