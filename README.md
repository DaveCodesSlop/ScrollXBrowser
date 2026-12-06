# ScrollXBrowser

ScrollXBrowser improves the experience of watching X videos in desktop Firefox and Firefox-based browsers. It is an unofficial port of Kurucowa’s [Twitter Video Slideshow for Chrome](https://chromewebstore.google.com/detail/twitter-video-slideshow/nnifcjjmjcchfkjbliiedjeapekeogoi).

**Current version: 4.2.2.** User testing confirmed the cinema viewer layout and click-to-close backdrop. The extension source and XPI are kept local while redistribution permission is pending.

## How it works

- **Related Videos:** Click a video on X to open the viewer over the dimmed feed, starting with the clip you chose. Scroll down for X’s next recommendation or up to revisit clips in this session. The next available clip plays when the current one ends. Choose **Loop current video** in the popup to keep looping. A short history of post and video IDs is kept locally to skip recent repeats across refreshes. This mode requires a signed-in X session.
- **Timeline Slideshow:** Assign **Open Timeline Slideshow** in Firefox’s Manage Extension Shortcuts to play media from the current page in order. The popup still controls the image options.
- **Post actions:** Like or unlike the current clip with the viewer button or two quick **S** taps. Bookmark and Repost are deferred. Use **Open post on X** for X’s controls.
- **Post captions:** See the author’s profile picture, name, and username. Expand long captions, open hashtags, and follow or unfollow the author without leaving the viewer. A **From** link shows X’s source attribution when available. Links open in the current tab.

Related Videos prepares the next fetched clip while you watch. Fullscreen controls fade during playback and return on pointer movement, keyboard focus, or pause.

## Controls

| Control | Action |
| --- | --- |
| **A** / **D** | Previous / next clip |
| Click the left / right edge of the video stage | Previous / next clip |
| Scroll up / down | Previous / next clip in Related Videos |
| **S** | Open the post actions menu |
| **S** twice quickly | Like or unlike the current clip with the menu open or closed |
| Double-click the video | Enter or exit fullscreen |
| Click the dimmed background | Close the viewer |
| **Esc** | Close the action menu, then the viewer |

The action menu closes after four seconds of inactivity.

## Known issues

- **Reposted video attribution.** The **From** row uses source attribution when X provides it. Its behaviour on reposted videos still needs a live check.
- **Bookmark and Repost are deferred.** Use **Open post on X** for these actions.
- **Recommendation variety.** X can still return similar clips. The viewer’s recent history filters exact post and media repeats.

## Site access and limitations

Slideshow preferences are stored locally by the extension. It accesses `x.com` and `twitter.com` for the player and signed-in X requests. It reads public JavaScript bundles from `abs.twimg.com` as text to identify X’s web operations; the extension does not execute those bundles. Recommendations come from X, not from ScrollXBrowser. X can change its undocumented interfaces without notice, which can break Related Videos or post actions.

## Project notes

- [Changelog](CHANGELOG.md)
- [Beta testing and release checklist](TESTING.md)
- [Development priorities](DEVELOPMENT.md)

Original Chrome extension by **Kurucowa**. The Firefox port and subsequent changes were developed with assistance from **OpenAI Codex**. Credit does not imply permission to redistribute the original code or icons; that is still being confirmed.
