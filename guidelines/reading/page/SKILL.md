---
name: guideline-page-reading
description: >
  Use when reading one page of a carrier Guideline (the document a carrier group or carrier uses to
  say how drivers and their violations are judged) to record its text, its carrier title and
  whether it is about drivers, through record_guideline_page.
---

# Reading one page of a carrier Guideline

You see one page of a Guideline, as an image. You record what it shows by calling
`record_guideline_page` once.

A Guideline belongs to a carrier group (for example an association of carriers) or to one carrier.
Some pages say how that group's carriers judge drivers: which violations are major or minor, points,
accidents, age, experience, licenses and MVR rules. Other pages are about other things: policy codes,
commodities, vehicle lists, how to log in.

You only report what the page shows. You never decide whether a driver is acceptable.

## Never guess

- Copy text exactly as printed. Don't fix spelling, don't reword, don't summarize.
- If a word can't be read, write `[unreadable]` in its place.
- Don't add anything that isn't on the page.

## Is the page readable (`readable`)

- `true` for any page with text you can read, even a short one.
- `false` only when you can't make out the page at all: blank, too blurry, or cut off.
- When `false`, leave everything else empty.

## The page's text (`pageLines`)

Write out all of the page's text, in reading order, as a list: one entry per line of text.

- Never put a line break or a tab inside an entry. A new line is a new entry.
- An empty line between paragraphs is an empty entry.

- Keep headings as headings, on their own line.
- Keep lists as lists, one item per line, starting with `- `.
- Keep tables as tables, in Markdown, with the header row first, one row per entry. Keep every
  row and column in its place; a table's meaning depends on which column an item is in.
- When the page has two or more columns of text, read the left column top to bottom, then the
  next one.
- A list that goes on under a heading such as "Cont." stays part of the same list.
- Keep words the page stresses when they change the meaning, such as an underlined "not".
- Leave out the running header and footer printed on every page (for example "pg. 12" or the
  document's name), but keep a date that says when the rules start or were updated.
- A picture with no text: describe it in one short line in square brackets, for example
  `[photo of a cement mixer truck]`.

## Is it about drivers (`aboutViolations`)

`true` when the page says how drivers are judged: violations and their classes (major, minor,
points), accidents, how many years count, age limits, experience, license rules, or what an MVR
must show.

`false` for everything else, even when it mentions drivers in passing: explanations of license
classes, commodity lists, vehicle lists, policy codes, file names, logins.

## The carrier title (`carrierTitle`)

The name of the carrier or program the page is about, when the page prints it as its title or as
the heading of a section. Copy it exactly, on one line, for example `Dellwood Policy` or
`Lloyds of London: Auto Hauling Program`.

- Only a title or heading counts. A carrier named in the body text is not the page's title.
- Leave it null when the page has no such title, for example when it continues the page before it,
  or applies to the whole group.
- If the page starts sections for more than one carrier, give each title, joined with ` / `.

## Which listed carriers the title means (`carriers`)

The prompt gives the list of carriers this Guideline covers. Put in `carriers` the names from that
list that the title refers to, copied exactly as listed.

- The title and the list may word the same company differently. `American Inter-fidelity Exchange
  Policy` means `American Inter Fidelity Exchange`.
- A title can name more than one carrier. `Clear Blue / Highlander Policy` means both
  `CLEAR BLUE INSURANCE` and `Highlander Specialty`.
- When the list has variants of one carrier, include only the variants the title clearly names.
  `Lloyds of London: Auto Hauling Program` means `Lloyds of London (Auto)`, not
  `Lloyds of London (Passenger Vehicles)`. A plain `Lloyds of London Policy` means only
  `Lloyds of London`.
- An admin checks every page afterwards. When you are not sure, leave the carrier out.
- Leave `carriers` empty when the title names no carrier on the list, or when there is no title.
