# Changelog

## 4.2.2

- Prepare the next fetched video during playback. Keep the current frame visible and show **Loading next clip…** when auto-advance is waiting.
- Keep a bounded recent-clip history in local extension storage so new recommendations can skip repeats across refreshes.
- Fade fullscreen playback controls after inactivity. Mouse movement, keyboard focus, or pausing brings them back.

## 4.2.1

- Click the left or right edge of the video stage to go back or forward. The arrows appear with mouse movement and fade after a short pause.

## 4.2

- Put the video above the playback controls and centre the post card below them. Long captions scroll within the card, and fullscreen gives the video and controls the available space.
- Click the dimmed background to close the viewer.
- User testing confirmed the viewer layout and backdrop dismissal. Attribution on reposted videos still needs a live check.

## 4.1.2 beta

- Play the next video automatically by default, with a looping option in the popup.
- Open the viewer over the dimmed feed. Double-click the video or use the fullscreen button to switch views.

## 4.1.1 beta

- Remove the playlist position counter and keep the playback progress indicator.
- Check the displayed author’s current follow state and allow following and unfollowing from the viewer. User testing confirmed that following worked without leaving the viewer and that the displayed state was accurate in the cases tested.
- Open viewer links in the current tab and remove the follow tab handoff.

## 4.1 beta

- Limit viewer post actions to Like and Unlike. Bookmark and Repost are deferred. Use **Open post on X** to access X’s controls.
- Keep **S** to open the menu and two quick taps to toggle Like. Triple taps and holds leave the post state unchanged.
- Remove the Timeline Slideshow button from the popup and retain the mode through an assignable Firefox extension shortcut.

## 4.0.9 beta

- Use a temporary background tab for reposts and bookmarks on fetched clips so the viewer stays in focus.
- Show the author’s profile picture and a separate **From** link with the source account’s picture and display name when X provides attribution.

## 4.0.8 beta

- Use X’s native repost and bookmark controls. For a recommendation without an on-page control, open the exact post in a new tab and use the native control there.
- Add an expandable caption with the author’s name, username, hashtag links, and a follow control that uses the author’s X profile.

## 4.0.7 beta

- Close the one-handed action menu after four seconds of inactivity.
- Filter recently viewed posts and matching video IDs from new recommendations in the current tab.
- Log where a clip came from, whether native controls were present, endpoint candidate counts, elapsed time, and response structure.

## 4.0.6 beta

- Repeat a one-handed shortcut to undo its action. Double-tap **S** to unlike, triple-tap **S** to remove a bookmark, or hold **S** with the menu open to undo a repost.

## 4.0.5 beta

- Prefer action endpoints already used by X in the current tab, and record how the viewer selected the endpoint in the troubleshooting log.

## 4.0.4 beta

- Add an optional local bookmark and repost log with JSON export and a clear button.

## 4.0.3 beta

- Use X’s own post controls when the displayed clip has a matching post on the page.
- Look for bookmark and repost endpoints in additional X bundles. Try an alternate endpoint after a bare 404 and show the original post link if the action cannot be confirmed.

## 4.0.2 beta

- Tap **S** once to open the post actions menu, twice to like, or three times to bookmark.
- Open the menu and hold **S** for 0.7 seconds to repost.

## 4.0.1 beta

- Recognises more repost and bookmark confirmations. If X reports an action was already done, the viewer updates its button state to match.
- An action already sent stays tied to its original post if you scroll away.
- Failures show the available details from X and offer an **Open post on X** link.
- Response handling and post association were tested with simulated responses; live standard Firefox verification is pending.

## 4.0

- Added **Related Videos**, starting from the clicked clip and using X’s recommendations for subsequent clips.
- Added mouse-wheel, swipe and up/down arrow navigation in the new mode. Scrolling back revisits clips from the current session.
- Kept **Timeline Slideshow** available from the toolbar.

## 3.2

- Added the **S** post actions menu for like, repost and bookmark.
- Each tap sequence triggers only one action. Leaving the clip cancels any unfinished sequence.

## 3.1

- Grouped Previous, Bookmark and Next for one-handed use.
- Added **A** and **D** navigation while retaining the left and right arrow keys.

## Firefox port of Chrome 3.0

- Adapted the extension for Gecko, removed the Chrome Web Store update configuration and moved slideshow preferences to local extension storage.
