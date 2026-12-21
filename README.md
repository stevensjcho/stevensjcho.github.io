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

## Edit a page

`now.md`, `til.md`, `cheatsheets.md`, `bookmarks.md`, `books.md`, `films.md` and `places.md` are single pages in Markdown. Edit the file, commit and push. Each has a comment at the top showing the line format.

To add another page, copy one of them, change `title` and `permalink`, and add a link to it in `index.html`.

## Files

- `_layouts/page.html`: the HTML skeleton around those pages.

- `_layouts/note.html`: the HTML skeleton around every note.
- `index.html`: the home page; the notes list is generated.
- `docs/template.html`: skeleton for a page written by hand in HTML, if ever wanted.
