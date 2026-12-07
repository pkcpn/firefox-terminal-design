# Firefox Terminal Design

## Preview

| Browser | Pinned tab | New tab |
| --- | --- | --- |
| <a href="screenshots/browser-overview.webp"><img src="screenshots/browser-overview.webp" width="280" alt="Firefox terminal theme"></a> | <a href="screenshots/pinned-tabs.webp"><img src="screenshots/pinned-tabs.webp" width="280" alt="Full-width pinned tab"></a> | <a href="screenshots/new-tab.webp"><img src="screenshots/new-tab.webp" width="280" alt="Static new-tab background"></a> |

[Minimal page context menu](userChrome.css#L387) - also hides extension menu entries.

## Setup

1. Enable `toolkit.legacyUserProfileCustomizations.stylesheets` in `about:config`.
2. Copy `userChrome.css` and `userContent.css` into your Firefox profile's `chrome` folder.
3. Restart Firefox.
