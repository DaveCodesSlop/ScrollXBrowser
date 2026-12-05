# ScrollXBrowser

ScrollXBrowser improves the experience of watching X videos in desktop Firefox and Firefox-based browsers. It is an unofficial port of Kurucowa’s [Twitter Video Slideshow for Chrome](https://chromewebstore.google.com/detail/twitter-video-slideshow/nnifcjjmjcchfkjbliiedjeapekeogoi).

**Current version: 4.0.9 beta.** This repository contains the project documentation. The extension source and XPI are not distributed here, and this is not a Mozilla Add-ons release. Related Videos has been tried in Zen. Live verification in standard desktop Firefox is pending.

## How it works

- **Related Videos:** Click a video on X to open a full-window viewer, starting with the clip you chose. Scroll down for X’s next recommendation or up to revisit clips in this session. Each clip loops until you move on. New recommendations skip recently viewed posts and matching video IDs in the current tab. This mode requires a signed-in X session.
- **Timeline Slideshow:** Choose **Start Timeline Slideshow** in the toolbar popup to play videos from the current page in order. Use this mode if Related Videos stops working.
- **Post actions:** The viewer uses X’s own controls for reposts and bookmarks. If the matching control is absent, it loads the exact post in a temporary background tab and checks whether the native control changed state while the viewer stays in focus.
- **Post captions:** See the author’s profile picture, name, and username, expand long captions, and open hashtags on X. A **From** link shows the video’s source account when X identifies it. The follow button opens the author’s profile and uses X’s own follow control. When the current follow state is unknown, it requests a follow.

## Controls

| Control | Action |
| --- | --- |
| **A** / **D** | Previous / next clip |
| Scroll up / down | Previous / next clip in Related Videos |
| **S** | Open the post actions menu |
| **S** twice quickly | Like or unlike the current clip with the menu open or closed |
| **S** three times quickly | Add or remove a bookmark with the menu open or closed |
| Hold **S** for 0.7 seconds | Repost or undo a repost. Open the menu first and pause briefly before holding. |
| **Esc** | Close the action menu, then the viewer |

The action menu closes after four seconds of inactivity.

**Reposts can be public.** For beta testing, use an account and post where a visible repost is appropriate. Check the confirmation or use the original post if you are unsure what was sent.

## Known issues

The current priority is reliable like, repost, and bookmark toggles, especially through the one-handed **S** gestures. The caption and attribution layout is suitable for now.

- **Reposts and bookmarks on fetched clips.** The visible 4.0.8 handoff worked in testing. The 4.0.9 background handoff still needs live Firefox checks for both adding and undoing each action. If the viewer can’t confirm a change, check the original post through **Open post on X**.
- **Like and unlike.** Liking worked consistently in earlier testing. Repeat the gesture to verify unlike, and check both directions on starting and fetched clips in the current build.
- **Recommendation variety.** Similar clips can still recur after refreshing the page, which clears the viewer’s in-memory deduplication history. This is a lower-priority limitation.

## Collect a troubleshooting log

Open the extension popup and turn on **Bookmark and repost log** before reproducing the issue. The log is off by default and keeps the latest 500 events in Firefox’s local extension storage. It records the input method, clip origin, native control availability, timing, and whether the background tab confirmed a change. For a like or unlike failure, record the steps, visible status, and actual state on X. It excludes post IDs, account handles, URLs, cookies, and response text.

Use **Save log** to export a JSON file or **Clear log** to erase stored entries. Turning the switch off pauses recording and keeps the existing log available for export.

## Site access and limitations

Slideshow preferences are stored locally by the extension. It accesses `x.com` and `twitter.com` for the player and signed-in X requests. It reads public JavaScript bundles from `abs.twimg.com` as text to identify X’s web operations; the extension does not execute those bundles. Recommendations come from X, not from ScrollXBrowser. X can change its undocumented interfaces without notice, which can break Related Videos or post actions.

## Project notes

- [Changelog](CHANGELOG.md)
- [Beta testing and release checklist](TESTING.md)
- [Development priorities](DEVELOPMENT.md)

Original Chrome extension by **Kurucowa**. The Firefox port and subsequent changes were developed with assistance from **OpenAI Codex**. Credit does not imply permission to redistribute the original code or icons; that is still being confirmed.
