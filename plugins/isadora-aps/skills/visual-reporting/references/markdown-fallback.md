# The report in markdown

Use this when there is no card: Claude Code, the mobile app, an older website plugin, or the user says they see nothing. The content is the same as the card's. Only the drawing changes.

## Order

1. The one-line answer.
2. KPI tiles as one line: **86** links checked · **6** need a fix · **2** to check by hand
3. The charts as text bars, in a code block.
4. Before/after as **Now / New** pairs.
5. Details as a table.
6. The next steps, numbered, instead of buttons.

## Text bars

Scale the longest bar to 30 blocks (`█`), round each bar to whole blocks, and give every row at least one block when its value is above 0. Put the number after the bar. Align the labels.

```
Work fine       ██████████████████████████████  78
Have moved      ██                               4
Don't open      █                                2
Check by hand   █                                2
```

Several kinds per row (pages ranked by problems): one letter per kind, with a key.

```
Tax changes for small businesses   ✗ ✗ → →    1 doesn't open, 2 moved
Year-end payroll checklist         ✗ →        1 doesn't open, 1 moved

✗ doesn't open   → has moved
```

## Before and after

> **1. Phone number** · Contacts › Hero
> **Now:** Phone: +1 555 123 4567
> **New:** Phone: +1 555 765 4321

## Google preview

> **Now** (title 7 of 60 characters, no short text)
> Payroll
> *(Google picks text from the page)*
>
> **Suggested** (45 of 60 · 147 of 155)
> Payroll Services for Growing Businesses | APS
> Run payroll, taxes and filings in one place…

Say it's how Google *may* show it.

## Screenshots

Screenshots need the card. Without it, say so in one line and keep the text before/after.
