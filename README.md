# ScrollXBrowser

ScrollXBrowser improves the experience of watching X videos in desktop Firefox and Firefox-based browsers. It is an unofficial port of Kurucowa’s [Twitter Video Slideshow for Chrome](https://chromewebstore.google.com/detail/twitter-video-slideshow/nnifcjjmjcchfkjbliiedjeapekeogoi).

**Current version: 4.0.5 beta.** This repository contains the project documentation. The extension source and XPI are not distributed here, and this is not a Mozilla Add-ons release. Related Videos has been tried in Zen. Live verification in standard desktop Firefox is pending.

## How it works

- **Related Videos:** Click a video on X to open a full-window viewer, starting with the clip you chose. Scroll down for X’s next recommendation or up to revisit clips in this session. Each clip loops until you move on. This mode requires a signed-in X session.
- **Timeline Slideshow:** Choose **Start Timeline Slideshow** in the toolbar popup to play videos from the current page in order. Use this mode if Related Videos stops working.
- **Post actions:** Like, repost or bookmark the current clip. If X rejects an action, the viewer shows the available error details and links to the original post.

## Controls

| Control | Action |
| --- | --- |
| **A** / **D** | Previous / next clip |
| Scroll up / down | Previous / next clip in Related Videos |
| **S** | Open the post actions menu |
| **S** twice quickly | Like the current clip with the menu open or closed |
| **S** three times quickly | Bookmark the current clip with the menu open or closed |
| Hold **S** for 0.7 seconds | Repost the current clip. Open the menu first and pause briefly before holding. |
| **Esc** | Close the action menu, then the viewer |

**Reposts can be public.** For beta testing, use an account and post where a visible repost is appropriate. Check the confirmation or use the original post if you are unsure what was sent.

## Known issues

- **Bookmarks:** A 4.0.4 test log captured a bookmark request that returned HTTP 404 after the shortcut triggered. Earlier attempts using X’s on-page controls showed the expected button changes. 4.0.5 prefers endpoints already used by X in the current tab. This change awaits live verification. If a bookmark is missing, use the original post on X.
- **Reposts:** The viewer has shown 404 and daily-limit messages while reposting from the original post worked. The 4.0.4 log also captured a request that returned HTTP 200 without a confirmed repost. If the viewer reports an error, use **Open post on X** to check the repost state before trying again.

## Collect a troubleshooting log

Open the extension popup and turn on **Bookmark and repost log** before reproducing the issue. The log is off by default and keeps the latest 500 events in Firefox’s local extension storage. It records the input method, action path, and outcome, including HTTP status and numeric X error codes when available. It excludes post IDs, account handles, URLs, cookies, and response text.

Use **Save log** to export a JSON file or **Clear log** to erase stored entries. Turning the switch off pauses recording and keeps the existing log available for export.

## Site access and limitations

Slideshow preferences are stored locally by the extension. It accesses `x.com` and `twitter.com` for the player and signed-in X requests. It reads public JavaScript bundles from `abs.twimg.com` as text to identify X’s web operations; the extension does not execute those bundles. Recommendations come from X, not from ScrollXBrowser. X can change its undocumented interfaces without notice, which can break Related Videos or post actions.

## Project notes

- [Changelog](CHANGELOG.md)
- [Beta testing and release checklist](TESTING.md)

Original Chrome extension by **Kurucowa**. The Firefox port and subsequent changes were developed with assistance from **OpenAI Codex**. Credit does not imply permission to redistribute the original code or icons; that is still being confirmed.
