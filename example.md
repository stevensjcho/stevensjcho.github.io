
## Adding a note

1. Create a file in `_posts/` named `YYYY-MM-DD-some-title.md`.
2. Put a title at the top, between two `---` lines.
3. Write the note in Markdown underneath.
4. Commit and push.

The date and the address come from the file name, and the home page lists
the note by itself.

```
---
title: "My new note"
---

## First section

Text goes here.
```

## What Markdown gives you

| Markdown            | Result                          |
|---------------------|---------------------------------|
| `## Heading`        | Section headings                |
| Three backticks     | Code blocks and terminal output |
| Single backticks    | Code inside a sentence          |
| Pipes and dashes    | Tables like this one            |
| `---` on its own    | A divider                       |
{: border="1" cellpadding="4"}

Tables have no borders unless the line `{: border="1" cellpadding="4"}`
follows them. Plain HTML also works anywhere inside a note.
