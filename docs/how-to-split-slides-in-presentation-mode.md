# How to Split Slides in Presentation Mode

MarkView turns a Markdown file into slides by cutting it at `---` lines or at headings. This guide shows how it
decides where to cut, and how to add speaker notes.

## How MarkView picks where to cut

MarkView checks your document in this order and uses the first rule that matches:

| Order | Your document has           | Slides are cut at |
| ----- | --------------------------- | ----------------- |
| 1     | At least one `---` line     | each `---` line   |
| 2     | Three or more `#` headings  | each `#` heading  |
| 3     | Three or more `##` headings | each `##` heading |
| 4     | None of the above           | nowhere: 1 slide  |

> **One `---` is enough.** A single `---` anywhere in the document switches MarkView to rule 1, even if you only meant
> it as a divider line in a document split by headings. Remove it, or add `---` between every slide.

Lines inside code blocks never count: a `---` or a `#` in a fenced code block does not start a slide. Front matter at
the top of the file does not count either.

## Slide limit

MarkView Basic presents decks of up to 10 slides; MarkView PRO has no limit. The count follows the rules above, so a
document split by headings has one slide per heading. To fit a longer document into 10 slides, add `---` only where a
new slide should start: rule 1 then takes over, and headings no longer start slides on their own.

## Split with `---` (recommended)

```markdown
# Quarterly Review

Payments team, December

---

## What shipped

- Faster checkout
- Refunds in one click

---

## Questions?
```

The line must contain exactly `---` and nothing else: `***`, `___`, `----` or `---` followed by spaces do not split.
Leave a blank line above it: otherwise the normal document view shows the line before it as a heading.

## Split by headings

With no `---` in the document, three or more `#` headings each start a slide. With fewer than three `#` headings but
three or more `##` headings, each `##` starts a slide, and anything before the first `##` (usually the `#` title)
becomes the first slide.

```markdown
# Quarterly Review

## What shipped

## What slipped

## Next quarter
```

This document gives four slides: the title, then one slide per `##` section.

## Speaker notes and hidden comments

Write notes for yourself in a `notes:` comment. They never appear on the slide; press `N` to show them in the notes
panel.

```markdown
## What shipped

- Faster checkout

<!-- notes: Mention the 30% drop in abandoned carts. -->
```

A slide can have several notes comments; each one shows as its own paragraph. Any other HTML comment (`<!-- … -->`) is
hidden and does not change how the slide is laid out.

## Warnings before the presentation starts

| Warning                    | Why                                 | What to do                                      |
| -------------------------- | ----------------------------------- | ----------------------------------------------- |
| No slide delimiters found  | None of rules 1–3 matched           | Add `---` between slides, or use headings       |
| Large code blocks          | A code block has more than 20 lines | Show a shorter excerpt, or split it over slides |
| This document is very long | More than 500 lines                 | Split it into several presentations             |

The warnings are advice: **Continue Anyway** starts the presentation as it is.

## Keyboard shortcuts

| Key                         | Action                  |
| --------------------------- | ----------------------- |
| `→`, `Space`, `Page Down`   | Next slide              |
| `←`, `Backspace`, `Page Up` | Previous slide          |
| `Home` / `End`              | First / last slide      |
| `1` – `9`                   | Go to slide 1–9         |
| `N`                         | Show or hide notes      |
| `P`                         | Start or stop auto-play |
| `F`, `F11`                  | Fullscreen              |
| `?`                         | Show all shortcuts      |
| `Esc`                       | Exit                    |

On a touch screen, swipe to change slides. With a right-to-left interface language (Arabic, Hebrew, Persian, Urdu),
the arrow keys and swipes follow the reading direction.
