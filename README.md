# stevensjcho.github.io

Plain 90s-style HTML pages, built from Markdown by GitHub Pages (Jekyll) on every push.

## Add a note

1. Create `_posts/YYYY-MM-DD-some-title.md`:

       ---
       title: "My new note"
       ---

       Text in Markdown.

2. Commit and push. The note appears at `/docs/some-title.html` and in the list on the home page.

This also works from the github.com editor: Add file > Create new file.

## Files

- `_layouts/note.html`: the HTML skeleton around every note.
- `index.html`: the home page; the notes list is generated.
- `docs/template.html`: skeleton for a page written by hand in HTML, if ever wanted.
