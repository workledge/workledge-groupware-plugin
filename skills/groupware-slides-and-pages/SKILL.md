---
name: groupware-slides-and-pages
description: Designs slides and laid-out pages as HTML in Workledge Groupware, such as training slides, a deck for a meeting, a visual guide or an overview with diagrams and charts. Use when the user wants slides, wants to show or present something to people, wants a policy or a manual to be easier to look at, or wants to change slides or a designed page that is already there, even if they only say "I have to explain this on Monday" or "nobody reads this, it is all text". Read it before you write any HTML, because HTML outside its rules is refused and nothing is saved. To write or correct a policy, a manual or an FAQ without a design, use groupware-policies.
---

# Design slides and pages

The slides or the page are one HTML document. Workledge checks it before saving, and one thing outside the rules refuses the whole document. `search` and `fetch` below are the tools of the Groupware connection, not a web search.

## Choose the form

- **Slides** (`format: "html_slides"`): shown to people one at a time, or turned like pages. Read `slides.md` before you write.
- **Page** (`format: "html_page"`): seen as a whole, where the layout itself explains something. Read `pages.md` before you write.
- **Markdown** (no `format`): rules, procedures and notes that people look up and correct often. This is the usual choice, because anyone can edit it later. Announcements and company events are never HTML: put the slides in a manual, and give its url in the announcement.

Read `html.md` too, for both forms: what the HTML and the CSS may contain. The three are files of this skill, next to this one.

## Decide the look first

Before the first line of HTML, settle one main point per slide or section, the colours, four or five text sizes, and the layout of each part.

- **Say the point in the heading.** "Claims now take three days", not "Overview of the new process".
- **Colours**: a dark one, a pale one, and one accent for the single thing to look at. Put them in CSS variables in `:root` and use them from there. Look for a manual with the company's colours and logo (`search`), and use what it says. If nothing is written, use the colours of the template. Do not guess the company's colours or draw a logo.
- **Text stands out from its background**: a contrast of at least 4.5 to 1, and 3 to 1 for large headings. Check it again after you change a colour. Colour alone never carries a meaning: put a word or a mark with it, because some readers cannot tell the colours apart.
- **When it does not fit, split it.** Do not shrink the text.
- **Only real content.** Every number, name and quote comes from the user or from something you read, with its source next to it. Without numbers, there is no chart. If something is missing, write "to be confirmed" there and tell the user.

What comes out by habit looks like every other generated page. Replace it:

| Habit | Instead |
|---|---|
| Purple or blue gradient | One flat colour, or white |
| Everything centred | One left edge that all parts share |
| A row of equal rounded cards | The important one large, the others smaller, divided by space or a thin line |
| Emoji as icons | A number, a word, or a small drawing of the subject itself |
| Decoration that says nothing | The chart, the map or the comparison that the reader needs |

## Write it

Take the template of `slides.md` or `pages.md` and change it: it already passes. The refusals that come up most are a script, a font or an image from outside, a CSS rule inside another rule, and words in CSS. `html.md` has all of the rules.

When it is refused, the reply lists what was found, on which line, and how to fix it (the first 20, and how many more). Look for the same mistake in the whole document, then send the whole document again.

## Save or change

1. Where it goes, whether there is one already, and how the approval works are the same as for any other page: follow groupware-policies.
2. Save it with `groupware_save_post` (`kind` is `manual`, and the title is in `values`), with `format`, and the document in `html` instead of `body`.
3. To change one, read it with `fetch`, with `with_html` set to true. The ordinary reply has only the words in it, so HTML written again from that loses the design. Change what was asked, keep the rest, and send the whole document.

## Before you show it

- Nothing of the template is left: no sample words, numbers, dates or drawings.
- If you can turn HTML into an image, look at every slide, and at a page also at phone width. Fix what is cut off, crowded or hard to read. If you cannot, tell the user that you have not seen how it looks.
- Show the user what is on each slide or in each section, and what you marked as to be confirmed. Send it after their yes.
