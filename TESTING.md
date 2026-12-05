# Beta testing and release checklist

## Verify post actions in 4.0.9

Use the local 4.0.9 beta and a signed-in X test account. Cover a starting clip, a fetched recommendation whose post is absent from the page, and a Timeline Slideshow clip. Use a test post where a visible repost is appropriate.

| Input | Check on X |
| --- | --- |
| Tap **S** once | The menu opens and the post state stays the same. |
| Double-tap **S**, then repeat | The first gesture likes and the second unlikes. Repeat with the menu initially open and initially closed. |
| Triple-tap **S**, then repeat | The first gesture saves a bookmark and the second removes it. The like and repost states stay the same. |
| Hold **S** with the menu initially closed | The menu opens and the repost state stays the same. |
| Pause with the menu open, hold **S** for 0.7 seconds, then repeat | The first hold reposts and the second undoes the repost. |

- [ ] Compare the shortcut results with the corresponding viewer buttons and the native controls on the original post.
- [ ] For reposting and bookmarking fetched clips, verify the viewer stays focused, the temporary tab closes, and the state on X matches the viewer.
- [ ] Navigate away during an incomplete gesture, then repeat after an action has been sent. Verify the incomplete gesture is cancelled and the sent action stays tied to its original post.
- [ ] Leave the menu idle for four seconds, then repeat while interacting with it. Check that it closes on inactivity and the timer resets on interaction.
- [ ] When an action cannot be confirmed, verify that **Open post on X** leads to the intended post.

## Capture a failure

Use the [troubleshooting log](README.md#collect-a-troubleshooting-log) for bookmark and repost failures. Record the browser and version, OS, extension version, playback mode, whether it was the starting clip or a recommendation, input method, expected and actual result, and visible error text. Compare with the state on X. For like or unlike failures, capture the same details in writing. Keep exports and private session information in the local workflow.

- [ ] Check that logging is off by default, that exported entries persist after reopening the popup, and that pausing preserves existing entries. Confirm that **Clear log** removes them.

## Playback and caption regression checks

- [ ] Open the intended starting clip and check that it loops. Scroll forward and backward in Related Videos, start a fresh session from a different clip, and verify Timeline Slideshow follows the page order.
- [ ] Check **A**, **D**, and **Esc**. Confirm that scrolling backward still revisits the clips in the current session.
- [ ] Check a long caption, hashtag links, the author’s picture and username, and the **From** link on a video with source attribution. Verify follow and unfollow on a test account.

## Before a public release

- [ ] Confirm redistribution rights or get written permission for the original Chrome code and icons before publishing the source or XPI. Don’t apply a licence to third-party material without the right to do so.
- [ ] Review site permissions and audit what signed-in requests transmit to X. Complete Firefox’s `browser_specific_settings.gecko.data_collection_permissions` declaration; local preference storage alone doesn’t settle this.
- [ ] Pass the live Firefox post-action and playback checks above.
- [ ] Prepare the package and any required reviewable source/build instructions, then submit for Mozilla signing.

[Mozilla submission guide](https://extensionworkshop.com/documentation/publish/submitting-an-add-on/) · [Add-on policies](https://extensionworkshop.com/documentation/publish/add-on-policies/) · [Firefox manifest reference](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_specific_settings)
