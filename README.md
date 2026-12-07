# Firefox Terminal Design

A custom Firefox theme setup using `userChrome.css` and `userContent.css` with a dark terminal-inspired style.

## Preview

Real screenshots from Firefox 161 on Windows, using a separate demo profile with
public example tabs and bookmarks. No personal browsing data is included. Click
a thumbnail to open the full-size image. The previews and full-size views use
the same lossless WebP files in `screenshots/`, without duplicate thumbnails.

| Browser overview | Full-size pinned tab | Static new-tab background |
| --- | --- | --- |
| <a href="screenshots/browser-overview.webp"><img src="screenshots/browser-overview.webp" width="280" alt="Firefox terminal theme with Google, Wikipedia and YouTube tabs and five example bookmarks"></a> | <a href="screenshots/pinned-tabs.webp"><img src="screenshots/pinned-tabs.webp" width="280" alt="Wikipedia pinned at normal tab width, with a visible title and no close button"></a> | <a href="screenshots/new-tab.webp"><img src="screenshots/new-tab.webp" width="280" alt="Native Firefox new-tab page showing the static dark green background"></a> |

The new-tab preview shows the background alone, with search and shortcuts turned
off in the demo profile. The theme itself preserves Firefox's native controls.

## Files

- `userChrome.css` – styles Firefox browser UI (tabs, toolbar, sidebar, menus)
- `userContent.css` – styles built-in pages like `about:newtab`, `about:home`, and `about:*`

## Active tab highlighting

The active tab uses a dark green fill, a neon green border and bottom accent,
and a bold, high-contrast title. Hovering over inactive tabs uses a softer fill
so the active tab stays distinct, including when hovered or pinned. The theme
supports both Firefox's `selected` and `visuallyselected` tab states.

## Full-size pinned tabs

In the horizontal tab bar, pinned tabs show their title and use Firefox's normal
maximum tab width (225 CSS pixels by default), with no close button. Regular tabs
keep Firefox's normal flexible sizing and may shrink when many tabs are open.
The pinned-tab area scrolls when it fills up. Vertical tabs keep Firefox's layout.

Pinning keeps a tab at the start of the strip and restores it when Firefox starts.
It does not lock the tab: it can still be closed through its context menu or a
middle-click. Right-click a tab and choose **Pin Tab** or **Unpin Tab** to toggle it.

## Minimal page context menu

`userChrome.css` reduces the right-click menu for links, images and selected text:

| Target | Available actions |
| --- | --- |
| Selected text | Copy |
| Link | Open Link in New Tab, Copy Link |
| Email link | Copy Email Address |
| Image | Save Image As, Copy Image, Copy Image Link |
| Linked image | Applicable link and image actions combined |

Firefox keeps control of which actions are available. The rule only hides other
entries, including separators and extension entries in these contexts. It does
not force unavailable actions to appear. Editable fields retain their standard
menu, including Paste, Cut and Undo. Empty-page, media, tab, toolbar and bookmark
menus are unchanged unless text, a link or an image is also targeted.

**Extension context-menu entries are hidden too.** For example, uBlock Origin's
right-click actions will be unavailable in the reduced menus. This hides access
to those actions; it does not disable uBlock Origin or its content blocking.
Use the extension's toolbar button for its controls, or remove the customization
below to restore the full context menu, including extension entries.

After updating your profile copy of `userChrome.css`, fully restart Firefox.
To undo this customization, remove the block headed `Minimal page context menu`
from that file and restart again. Firefox updates can change internal menu IDs.

Manual verification in Firefox after installation:

- Right-click selected text, a link, an image and a linked image; compare with the table.
- Right-click a text field with an empty clipboard; verify Paste and Undo remain.
- Check a blank page area, a video, a tab and a bookmark retain their usual menus.
- Check that hidden Firefox actions stay hidden and no empty separators appear.

## Setup

1. Enable `toolkit.legacyUserProfileCustomizations.stylesheets` in `about:config`.
2. Place `userChrome.css` and `userContent.css` into your Firefox profile `chrome` folder.
3. Restart Firefox.

The `userContent.css` rules include a nearly black background with a subtle,
static green radial glow for Firefox's built-in `about:newtab` and `about:home`.
It uses no grid, scanlines or animation. It persists across browser
restarts and keeps Firefox's own search field, shortcut icons, context menus,
and customization controls. No extension or Mozilla signing is required.

Shortcut menu buttons appear on hover, keyboard focus or while their menu is
open. They retain Firefox's native three-dot icon without the theme's input
border. The page styles apply only to built-in `about:` pages; extension pages
keep their own colors and controls.
