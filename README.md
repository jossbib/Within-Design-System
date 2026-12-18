# WITHIN Design System

WITHIN's design decisions, written down as plain text files that both people and AI tools can read.

> **Status: in progress.** The slide layout rules, slide types, AI prompts, colours, typography, logos, imagery and the asset files are complete (first version). Testing rounds 1 to 3 of the AI prompts are done and their fixes are in (December 2026); rounds 2 and 3 restyled a real proposal deck. The next round checks the round 3 fixes. Web and print rules are a later phase.

## What this is

The brand book in Google Slides shows what the brand looks like. These files describe the same rules in words, so that:

- anyone on the team can look up a colour, font or layout rule quickly
- the rules can be pasted into (or read by) an AI tool, so the slides it builds stay on brand
- there is one place to update when something changes

## Where things live

| What | Where |
|---|---|
| Brand book (work in progress) | [Google Slides](https://docs.google.com/presentation/d/10adt0hE1NL03DJu31Li8YJrdnTZbtgfCTYKqPR8RuIU/edit) |
| Slides template (work in progress) | [Google Slides](https://docs.google.com/presentation/d/12cLMgwcRBp7VKIyOsD7nw_SfdtX-6VomW4JtgKs-3xc/edit) |
| Written rules | This repository |
| Logo, graphic and photo files | [assets/](assets/) |

## Structure

```
├── README.md                 You are here
├── 01-foundations/           The core brand rules
│   ├── logos.md
│   ├── colours.md
│   ├── typography.md
│   └── imagery.md
├── 02-presentations/         How the rules apply to slides
│   ├── layout-rules.md
│   ├── slide-types.md
│   └── ai-prompts.md
├── 03-digital-web/           How the rules apply on the website
│   └── web-components.md
├── 04-print/                 How the rules apply in print
│   └── print-specs.md
└── assets/                   Source files
    ├── logos/
    ├── graphics/
    ├── icons/
    └── photography/
```

## What's in each file

| File | What it covers | Status |
|---|---|---|
| [logos.md](01-foundations/logos.md) | Logo versions and how to use them | Complete (first version) |
| [colours.md](01-foundations/colours.md) | Colours, approved pairings and how to use them | Complete (first version) |
| [typography.md](01-foundations/typography.md) | Fonts and text styles | Complete (first version) |
| [imagery.md](01-foundations/imagery.md) | Brand graphics, photography and icons | Complete (first version) |
| [layout-rules.md](02-presentations/layout-rules.md) | Spacing, text limits and layout rules for slides | Complete (first version) |
| [slide-types.md](02-presentations/slide-types.md) | The slides in the template and when to use each | Complete (first version) |
| [ai-prompts.md](02-presentations/ai-prompts.md) | Ready-made prompts for restyling, planning and writing decks with AI | Complete (first version) |
| [web-components.md](03-digital-web/web-components.md) | Website rules | Later phase |
| [print-specs.md](04-print/print-specs.md) | Print rules | Later phase |
| [assets/README.md](assets/README.md) | Logo, brush stroke, icon and photo files | Complete (first version) |

## How to use this with AI

WITHIN uses a shared Claude project that already holds the rules and the starter prompt. AI helps with two jobs.

**Restyle an existing deck.** With Google Drive connected, Claude edits a copy of an old or off-brand deck in Google Slides and brings it in line with the rules. It keeps the content and lists anything it couldn't do, such as uploading photos. Make a copy of the deck first, then send the restyle prompt with its link.

**Plan and write a new deck.** AI plans the deck and writes the words; a person builds it from the slides template. The same files work in other AI tools. In short:

1. Open the WITHIN decks Claude project and start a new chat. In other AI tools, attach [slide-types.md](02-presentations/slide-types.md) and [layout-rules.md](02-presentations/layout-rules.md) and send the starter prompt instead.
2. Give it the brief and ask for an outline, with a slide type for each slide.
3. Ask it to write the text for each slide, within the text limits.
4. Make a copy of the slides template and paste the text in. Don't start from an old deck.
5. Download the deck as a PDF and ask the AI to check it against the rules.
6. Report anything the AI got wrong, so it can be added to Lessons learned.

The prompts for each step are in [ai-prompts.md](02-presentations/ai-prompts.md).

## Keeping it up to date

To be agreed: who can make changes, and how to request a new rule or slide type.
