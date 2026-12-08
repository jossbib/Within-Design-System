# AI prompts

Ready-made prompts for planning and writing on-brand decks with AI tools.

> **Status: complete (first version), not yet tested.** WITHIN uses Claude, so the main workflow below is set up for Claude. The rules and prompts are plain Markdown and work in any chat-based AI tool; see [Using other AI tools](#using-other-ai-tools). They'll be tested on real decks, and anything the AI gets wrong goes into [Lessons learned](#lessons-learned).

## How to use these prompts

**The AI plans and writes. A person builds the deck from the slides template.** AI tools can't yet build reliably inside a Google Slides template, and slides they generate themselves (a .pptx file, or a tool like Gamma) skip the template's layouts. That's where decks drift off brand. So use AI for the thinking and the words, then build in Slides.

### Set up the Claude project (once)

The brand owner does this once. After that, nobody needs to find, download or attach files.

1. In Claude, create a project called "WITHIN decks".
2. In the project's files, add files from GitHub: connect GitHub if asked, choose the Within-Design-System repository, and select [slide-types.md](slide-types.md), [layout-rules.md](layout-rules.md), [typography.md](../01-foundations/typography.md), [colours.md](../01-foundations/colours.md) and [imagery.md](../01-foundations/imagery.md).
3. Paste the [starter prompt](#starter-prompt) into the project's instructions, without its last line ("Reply Ready...").
4. Share the project with the team.

**When the rules change on GitHub,** open the project and sync its GitHub files so Claude has the latest version.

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

The same files and prompts work in ChatGPT, Gemini, Copilot or any other chat-based AI tool. The only difference is step 1: instead of opening the Claude project, start a new chat, attach [slide-types.md](slide-types.md) and [layout-rules.md](layout-rules.md), and send the [starter prompt](#starter-prompt). Then carry on from step 2.

**Getting the files:** on GitHub, open the file and use the **Download raw file** button (top right of the file), then attach it to the chat. Or click **Raw**, select all, and paste it in.

**Projects in other tools (optional):** ChatGPT Projects and Gemini Gems work like the Claude project. Add the same five files, paste the starter prompt into the instructions, and re-upload the files whenever they change on GitHub.

## Starter prompt

In the Claude project, this is already in the instructions. In other tools, send it first, with slide-types.md and layout-rules.md attached. It sets the rules for the rest of the chat.

```
You're helping me plan and write a presentation for WITHIN, a leadership development consultancy. I'll build the slides myself in WITHIN's Google Slides template, so your job is the structure and the words, not the design.

You have two files, attached to this chat or in this project's files. Read both before answering:
- slide-types.md: the slide types in the template, what each is for and the text limits for each
- layout-rules.md: the brand rules for slides, including text sizes and things to avoid

Follow these rules throughout:
1. Use only the slide types in slide-types.md, named exactly as they are there, with the template slide number. If no type fits, say so; don't invent one.
2. Keep to each slide type's text limits. If content doesn't fit, split it over two slides or suggest a different type. Never suggest smaller text or tighter spacing.
3. One idea per slide.
4. UK English ("behaviours", "organisation", "programme"). The only exception is the client's own words, such as quotes or phrases they use, which keep their spelling.
5. Sentence case for titles, headings and labels. No full stop at the end of a title or heading.
6. Titles: short, one line on standard slides. If a title gets wordy, move the framing words into an eyebrow.
7. Emphasis in body text is Gelasio Bold, a few words at most. Mark it with **double asterisks**. Never suggest Magenta or italics for emphasis.
8. Don't write the footer, page numbers or copyright line; the template has them.
9. Don't make up facts, figures, client names, quotes, results or prices. If you need something I haven't given you, write [TO CONFIRM: what's needed] and carry on.
10. Never generate images of people, cover images or brush strokes. For photos, tell me what kind of photo is needed and I'll choose one from WITHIN's own library.

Reply "Ready" and a one-line summary of the slide types you can use. Then wait for my brief.
```

## Building a deck

### Plan a deck

Use this once the AI has replied "Ready". The more of the brief you give it, the better the outline.

```
Here's the brief for a new deck.

Client: [client name]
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

Old decks are useful for content, not for layout. Use this to rewrite old slides into the current slide types.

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
- US spelling outside client quotes
- titles that aren't sentence case or end with a full stop
- Magenta or italics used to emphasise body text
- Magenta used on more than about a fifth of the text on a slide
- more than one divider or brush stroke on a slide
- the logo on content slides
- placeholder text left in from the template, or [TO CONFIRM] notes still in place
- facts or figures that differ between slides, such as prices, dates or names

Don't list things that are fine. If you're not sure whether something breaks a rule, list it as "to check" rather than as a problem. You can't see exact sizes in a PDF, so don't guess point sizes.
```

## Things AI should never do

These are already in the starter prompt. If an AI tool does any of them, correct it in the chat and report it for [Lessons learned](#lessons-learned).

- **Design or generate the slides itself,** as a .pptx, an image or in another tool. Decks are built from the slides template.
- **Invent a slide type** or rename one. Only the types in [slide-types.md](slide-types.md).
- **Make up content:** facts, figures, prices, results, client names, logos or quotes. Gaps are marked [TO CONFIRM].
- **Change a client's words,** including their spelling, in quotes or phrases they use.
- **Fix overflow by shrinking text or spacing.** Cut words, split the slide or change the slide type.
- **Use US spelling** in WITHIN's own words.
- **Use Magenta or italics for emphasis** in body text, or bold whole sentences.
- **Generate photos of people, cover images or brush strokes,** or suggest stock photos of people.
- **Suggest icons from any set other than Lucide.**
- **Suggest colours, fonts or graphics outside the brand,** such as a new colour or a different font to make something stand out.

## Lessons learned

A running list of fixes, added whenever an AI tool gets something wrong. When a lesson keeps coming up, add it to the starter prompt as well.

| Date | Tool | What went wrong | Fix |
|---|---|---|---|
| None yet | | | |
