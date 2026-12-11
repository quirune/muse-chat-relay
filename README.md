# muse-chat-relay

A tiny, generic link relay page hosted on GitHub Pages.

## What it does

Opening the page with a `to` query parameter redirects the browser to a
`hatch://thread/<id>` deep link:

```
https://quirune.github.io/muse-chat-relay/?to=<chat-id>
```

The page itself is intentionally blank (plain white) and contains no
identifiers. The destination is supplied entirely by the URL, so the
same page can relay to any chat.

## Why

Some in-app web views cannot open custom URL schemes directly. Routing
through a plain HTTPS page that immediately redirects to the deep link
works around that limitation.

## Notes

- The `to` value must be a UUID; anything else is ignored and the page
  stays blank.
- No tracking, no external resources, no dependencies. One static HTML
  file.
