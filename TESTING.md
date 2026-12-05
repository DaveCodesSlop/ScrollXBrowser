# Beta testing and release checklist

## Verify 4.0.3 in desktop Firefox

Use an existing private test build and a signed-in X test account. There is no installer in this repository. Record the browser and version, OS, extension version, and whether the issue happened in Related Videos or Timeline Slideshow.

- [ ] Click a video post. Confirm the viewer starts with that exact clip and it loops.
- [ ] Scroll down to load a recommended clip, then scroll up to return to the original. Click a different video from the timeline and check that it starts a fresh session.
- [ ] Tap **S** once and verify that it opens the menu without changing the post. Double-tap **S** with the menu closed and again with it already open. Verify that each double-tap only likes the current clip.
- [ ] On a recommended clip, triple-tap **S** with the menu closed. Scroll away immediately. Check that X Bookmarks contains the original clip and that the clip's like and repost states stay the same. Repeat with the menu already open.
- [ ] Use the viewer’s Bookmark button to add and remove a bookmark on the starting clip, a recommended clip, and a Timeline Slideshow clip. Verify each change in X.
- [ ] On a test post where a visible repost is appropriate, hold **S** from a closed menu and verify that it only opens the menu. Release **S**, then hold it for 0.7 seconds with the menu open. Verify that one repost lands on the intended post, then undo it if needed.
- [ ] Begin an action sequence and navigate away before it completes. Check that the unfinished sequence is cancelled.
- [ ] If an action fails, confirm the error is useful and **Open post on X** leads to the affected post.
- [ ] Start **Timeline Slideshow** from the toolbar and check it still browses the current page’s videos in order.
- [ ] Check **A**, **D** and **Esc**. Verify that the selected action cannot apply to the next clip after scrolling.

For a bug, include exact steps, expected versus actual behaviour, and the visible error text. Don’t include cookies, account tokens, or other private session data.

## Verify the 4.0.4 troubleshooting log

- [ ] Confirm a fresh installation has logging off and that **Save log** reports no entries after a bookmark or repost attempt.
- [ ] Enable **Bookmark and repost log** in the popup, try the bookmark shortcut and toolbar button, then make a deliberate repost on a test post. Export the log and verify it identifies the input method and shows the outcome for each attempt.
- [ ] Reopen the popup and export again to check persistence. Turn logging off and verify that another attempt adds no entries. Use **Clear log** and verify there is nothing left to export.

## Verify endpoint selection in 4.0.5

- [ ] Enable **Bookmark and repost log**. On a starting clip, bookmark through X’s own controls, then try the viewer’s bookmark shortcut on a recommended clip whose post is absent from the page. Verify whether it appears in X Bookmarks.
- [ ] If an action fails, export the log and record whether it shows `endpoint-observed`, `endpoint-accepted`, or `endpoint-bundle`, along with the response status and visible error text. Check whether **Open post on X** opens the intended post.

## Verify one-handed toggles in 4.0.6

- [ ] Double-tap **S** to like, then repeat to unlike. Triple-tap **S** to save a bookmark, then repeat to remove it.
- [ ] Open the menu and hold **S** to repost a test post. Release **S** and repeat the hold to undo the repost. Verify both changes on X.
- [ ] Repeat on the starting clip and on a recommended clip. If an action fails, export the log and check the post directly on X.

## Verify menu timeout, recommendations, and logging in 4.0.7

- [ ] Open the action menu and leave it idle for four seconds. Verify that interacting with the menu resets the timer and that the hold and tap gestures still work before it closes.
- [ ] Watch several recommendations, then start another viewer session in the same tab. Check for repeated posts or the same video shared in different posts. Verify that scrolling backward still revisits clips from the active session.
- [ ] With logging enabled, compare attempts on the starting clip and on clips fetched by the viewer. Check that the export shows clip origin, native control availability, and response structure for failures.

## Verify native actions and post captions in 4.0.8

- [ ] Repost and bookmark a starting clip, then undo both actions. Confirm each change on X.
- [ ] Repeat on a recommended clip whose post is absent from the page. Check that the new tab opens the exact post, the action toggles there, and the viewer stays on the same clip when you return.
- [ ] Check the author name and username on starting and recommended clips. Expand a long caption, open a hashtag, and verify the next clip starts with a collapsed caption.
- [ ] Follow and unfollow a test account from the caption and verify the state both in the viewer and on the author’s X profile.

## Verify background actions and video attribution in 4.0.9

- [ ] On a recommended clip, add and remove a repost and a bookmark. Check that the viewer remains focused and the temporary tab closes after each attempt. Verify the resulting state on X.
- [ ] Check an original video and a post sharing someone else’s video. Verify that the caption author and the **From** account display the right pictures and that **From** opens the source post or profile.
- [ ] If a background action fails, check that the viewer stays focused and that **Open post on X** opens the intended post.

## Before a public release

- [ ] Confirm redistribution rights or get written permission for the original Chrome code and icons before publishing the source or XPI. Don’t apply a licence to third-party material without the right to do so.
- [ ] Review site permissions and audit what signed-in requests transmit to X. Complete Firefox’s `browser_specific_settings.gecko.data_collection_permissions` declaration; local preference storage alone doesn’t settle this.
- [ ] Pass the live Firefox checks above and decide whether the repost shortcut needs a safer default.
- [ ] Prepare the package and any required reviewable source/build instructions, then submit for Mozilla signing.

[Mozilla submission guide](https://extensionworkshop.com/documentation/publish/submitting-an-add-on/) · [Add-on policies](https://extensionworkshop.com/documentation/publish/add-on-policies/) · [Firefox manifest reference](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_specific_settings)
