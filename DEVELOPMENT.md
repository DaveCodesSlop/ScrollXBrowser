# ScrollXBrowser development

The current documented local build is **4.0.9 beta**. Related Videos has been tried in Zen. Live verification in standard desktop Firefox is pending. See the [changelog](CHANGELOG.md) and the [Firefox testing checklist](TESTING.md).

## Local development and public GitHub

- Use the local beta checkout for extension development and testing. Run `git remote -v` from that checkout to confirm it has no push remote.
- Use a separate clone of this public GitHub repository for documentation, bug reports, and original work that contains no material from the Chrome extension. Keep the port's source, patches, Git history, original icons, and packaged builds (including XPIs and ZIPs) in the local workflow while redistribution permission is pending.
- With each new local test build, commit the current version, changelog, and any applicable testing or known-issue updates to public GitHub. Keep the extension source, XPI, and exported logs in the local workflow.
- In public bug reports, record the browser and version, OS, extension version, playback mode, steps to reproduce, expected and actual behaviour, and visible error text. Keep request headers, credentials, other private session data, and source excerpts out of reports.

## Behaviour to preserve

1. **Keep reposts deliberate.** One tap of **S** opens the action menu. Two quick taps like and three bookmark. To repost, open the menu, pause briefly, then hold **S** for 0.7 seconds. Repeat the same gesture to undo an active action. Holding **S** from a closed menu should only open it.
2. **Keep each action tied to its clip.** Navigating away cancels an unfinished shortcut. Once the viewer sends an action, it stays tied to the original post. If the action cannot be confirmed, show the available error details and offer **Open post on X** for the affected post.
3. **Keep both playback modes usable.** Related Videos starts from the clicked clip and lets viewers revisit earlier clips in that session. Timeline Slideshow remains available from the toolbar if recommendations stop working.

## Next beta priorities

Stabilise like, repost, and bookmark toggles, with the one-handed **S** controls as the primary test path. Defer caption and other UI refinements while validating post actions.

- The visible native-control handoff for fetched clips worked in 4.0.8. In 4.0.9, reposts and bookmarks use a temporary background tab when the native control is unavailable on the viewer page. Verify both directions against the actual state on X, including after the tab closes.
- Liking was consistent in earlier testing. Verify like and unlike in the current build across playback modes and compare the shortcut with the viewer button.
- Use the [4.0.9 post-action checklist](TESTING.md#verify-post-actions-in-409) to reproduce failures. Compare gesture recognition, target selection, and confirmation, and record whether X’s own controls work on the same post.

## Before distributing the extension

Confirm separately what permission covers for the original Chrome code and icons, including public GitHub hosting and Mozilla distribution. Retain any required notices. If permission covers the code but excludes the icons, replace them with original assets before distributing a build. If the port cannot be redistributed, the behaviour above can guide an independent implementation using original code and assets. See the [public release checklist](TESTING.md#before-a-public-release) for the remaining release work.
