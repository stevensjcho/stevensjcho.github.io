---
title: "cheatsheets"
layout: page
permalink: /cheatsheets.html
---

<!-- Commands i keep looking up. One "## heading" per tool. -->

- [github pages](#github-pages)

## github pages

Is Pages on for a repo? A 404 means it is off.

```
gh api repos/OWNER/REPO/pages
```

Switch Pages on, building from the root of `main`:

```
gh api -X POST repos/OWNER/REPO/pages -f 'source[branch]=main' -f 'source[path]=/'
```

Status of the latest build (`building`, `built` or `errored`):

```
gh api repos/OWNER/REPO/pages/builds/latest -q .status
```
