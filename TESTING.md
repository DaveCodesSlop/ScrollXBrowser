# Beta testing and release checklist

## Verify 4.1.1 beta

User testing confirmed that in-viewer following works and that the button displays the correct follow state in the cases tested. Bookmark and Repost are deferred.

- [ ] On a starting and a fetched clip, like and unlike using the viewer button and two quick **S** taps. Verify the state on the exact post.
- [ ] Confirm one tap opens the menu. Try a triple tap, a long hold, and navigation during a tap sequence. Verify there is no state change and no background tab opens.
- [ ] Open a clip from an account you already follow. Check **Following**, then follow and unfollow a test account from a fetched clip. Verify the state when you revisit the clip and after changing it elsewhere on X.
- [ ] Check that the playlist count is gone and that caption links, including **Open post on X**, use the current tab.

## Capture a failure

Record the browser and version, OS, extension version, playback mode, clip type, input, expected and actual result, and visible error text. Compare action state with the original post on X. Keep private session information in the local workflow.

## Playback and caption regression checks

- [ ] Open the intended starting clip and check that it loops. Scroll forward and backward in Related Videos, start a fresh session from a different clip, and verify Timeline Slideshow follows page order and honours image settings when started with the assignable Firefox shortcut.
- [ ] Check **A**, **D**, and **Esc**. Confirm that scrolling backward still revisits the clips in the current session.
- [ ] Check a long caption, hashtag links, the author’s picture and username, and the **From** link on a video with source attribution. Verify follow and unfollow on a test account.

## Verify the 4.2 viewer

- [x] User testing confirmed the viewer layout and click-to-close backdrop.
- [ ] On a reposted video, verify whether the **From** row identifies and links to the original video when X provides source attribution.

## Verify edge navigation in 4.2.1

- [ ] Move the mouse near each edge on portrait and landscape clips. Check that the arrow fades after the mouse stops and that clicking the same edge still navigates.
- [ ] Check the previous edge on the first clip and the next edge while a recommendation loads. Verify that centre clicks still toggle playback and the dimmed backdrop still closes the viewer.

## Verify playback continuity in 4.2.2

- [ ] Let a recommendation end with the next clip ready and again with a slow connection. Check that the current frame and **Loading next clip…** stay visible while needed and that only one clip advances.
- [ ] Refresh X and start another session. Verify that new recommendations skip recent repeats, that deliberately opening a recent clip still works, and that previous navigation revisits clips from the active session.
- [ ] In fullscreen, verify that controls fade during playback and return on pointer movement, keyboard focus, or pause. Check that they stay visible in cinema mode.

## Before a public release

- [ ] Confirm redistribution rights or get written permission for the original Chrome code and icons before publishing the source or XPI. Don’t apply a licence to third-party material without the right to do so.
- [ ] Review site permissions and audit what signed-in requests transmit to X. Complete Firefox’s `browser_specific_settings.gecko.data_collection_permissions` declaration; local preference storage alone doesn’t settle this.
- [ ] Pass the live Firefox checks above and review the undocumented web-client requests used for following and for likes on fetched clips without native controls.
- [ ] Prepare the package and any required reviewable source/build instructions, then submit for Mozilla signing.

[Mozilla submission guide](https://extensionworkshop.com/documentation/publish/submitting-an-add-on/) · [Add-on policies](https://extensionworkshop.com/documentation/publish/add-on-policies/) · [Firefox manifest reference](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_specific_settings)
