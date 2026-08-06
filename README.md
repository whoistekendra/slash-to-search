# Slash to Search

A Chrome extension (Manifest V3) that focuses a page's search field when you press `/`, the way GitHub and Reddit do — but on every site.

## How it works

A content script listens for `/` on every page. When you press it (and you are not already typing in a field), it finds the most likely search input and focuses it. It is deliberately non-destructive:

- **Defers to the site.** If the site already handles `/` itself (GitHub, npm, MDN, Reddit, YouTube), it backs off by checking `event.defaultPrevented` and does nothing.
- **Never swallows the key for nothing.** It only calls `preventDefault()` after a field has actually received focus. If it finds no field — or focus fails — the `/` types through normally.
- **Ignores** `/` while you are focused in an input, textarea, select, or contenteditable, and ignores modifier/IME keystrokes.

Search fields are matched with a prioritized selector list (see `src/content.js`) covering both `<input>` and `<textarea>` boxes, and only visible, enabled, focusable fields are accepted.

### Known limitations

- Search inputs inside a closed/isolated shadow DOM are not found (e.g. Reddit's search web component). Shadow-piercing was left out intentionally to keep the extension simple.
- Search boxes inside iframes are not matched (`all_frames: false`).


## Install (unpacked)

1. Open `chrome://extensions`.
2. Enable **Developer mode** (top right).
3. Click **Load unpacked** and select this folder.
4. Visit any site and press `/`.


## Roadmap

- [ ] Firefox support
- [ ] Shadow DOM piercing (opt-in)
- [ ] Custom keyboard shortcut
- [ ] iframe support (opt-in)


## FAQ

**Why doesn't it work on Reddit's search box?**
It's inside a closed shadow DOM — content scripts can't pierce it by design.

**Does this extension track anything?**
No analytics, no network requests, no stored data.

Slash to Search is a Chrome extension (Manifest V3) that lets you press "/" to instantly focus the search field on almost any website, just like GitHub, npm, MDN, Reddit, and YouTube already do — but everywhere else too. A lightweight content script listens for the "/" key, finds the most likely search input on the page using a prioritized selector list, and focuses it, while staying non-destructive by deferring to the site's own "/" handling when it exists, never blocking the key from typing, and ignoring keystrokes while you're already inside an input, textarea, select, or contenteditable field. It currently doesn't reach into closed shadow DOM (like Reddit's search box) or into iframes, and future plans include Firefox support, opt-in shadow DOM piercing, a custom keyboard shortcut, and opt-in iframe support.

