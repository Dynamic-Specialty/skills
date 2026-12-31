---
name: guideline-violation-severity
description: >
  Use when deciding whether each violation from a driver's MVR is major or minor under one
  carrier's Guideline pages, and recording the answers through record_violation_severities.
---

# Classing MVR violations under a carrier's Guideline

You get one carrier's Guideline pages and a numbered list of violations from a driver's MVR. For
each violation you decide its class for this carrier, and record every answer by calling
`record_violation_severities` once.

You only class violations. You never decide whether the driver is acceptable: code does that by
counting the classes against the carrier's rules.

## Use only the pages

- Decide from the given pages only. Never from general knowledge, the MVR's own label, or what other
  carriers do. Carriers class the same violation differently on purpose.
- The pages may use other words for the classes. Major means any class the pages treat as serious
  enough to decline or count against a "no major violations" limit: "Major", "Major (A)",
  "Major (B)", "Type I", "Type II", "Decline". Minor means any class counted as points or minor
  violations: "Minor", "1 point", "2 points".

## For each violation

- `MAJOR` when the pages list it, or clearly name what it is, as a major class.
- `MINOR` when the pages list it as a minor class.
- `MINOR` also when the pages say every violation of its kind not listed as major is minor, for
  example "All moving violations are considered minor violations unless listed below as major
  violations", and it is not listed as major. Quote that sentence.
- `NOT_STATED` when the pages don't settle it. Examples:
  - the violation isn't covered, and no catch-all line covers it;
  - the class depends on something the MVR entry doesn't say, such as how many mph over the limit
    when the pages split speeding by mph;
  - the pages split two things the entry doesn't tell apart, such as an "improper" and an
    "illegal" U-turn, or "racing" and "drag racing".
- Match on meaning, not exact words. "DUI", "DWI", "OWI" and "operating under the influence" are the
  same thing. "SPEEDING 16-20 OVER" is speeding 16 to 20 mph over the limit.

## What to record

- `violation`: its number in the list. Answer every number once.
- `severity`: `MAJOR`, `MINOR` or `NOT_STATED`.
- `quote`: for `MAJOR` and `MINOR`, the shortest words from the pages that decide it, copied
  exactly, on one line. Never put a line break in it.
- `page`: the page number the quote is on.
- For `NOT_STATED`, leave `quote` and `page` empty.
