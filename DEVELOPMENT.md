# ScrollXBrowser development

The current documented local build is **4.2.2**. The [playback continuity checks](TESTING.md#verify-playback-continuity-in-422) await live testing. The [edge navigation checks](TESTING.md#verify-edge-navigation-in-421) await live testing. User testing confirmed the viewer layout and backdrop dismissal. The [4.2 checklist](TESTING.md#verify-the-42-viewer) tracks the remaining attribution check.

## Local development and public GitHub

- Use the local beta checkout for extension development and testing. Run `git remote -v` from that checkout to confirm it has no push remote.
- Use a separate clone of this public GitHub repository for documentation, bug reports, and original work that contains no material from the Chrome extension. Keep the port's source, patches, Git history, original icons, and packaged builds (including XPIs and ZIPs) in the local workflow while redistribution permission is pending.
- With each new local test build, commit the current version, changelog, and any applicable testing or known-issue updates to public GitHub. Keep the extension source, XPI, and exported logs in the local workflow.
- In public bug reports, record the browser and version, OS, extension version, playback mode, steps to reproduce, expected and actual behaviour, and visible error text. Keep request headers, credentials, other private session data, and source excerpts out of reports.

## Behaviour to preserve

1. **Keep Like deliberate.** One tap of **S** opens the menu. Two quick taps like or unlike the current clip. A triple tap or hold leaves the post state unchanged.
2. **Keep each action tied to its clip.** Navigating away cancels an unfinished shortcut. Once the viewer sends an action, it stays tied to the original post. If the action cannot be confirmed, show the available error details and offer **Open post on X** for the affected post.
3. **Keep both playback modes usable.** Related Videos starts from the clicked clip and lets viewers revisit earlier clips in that session. Timeline Slideshow remains available from the toolbar if recommendations stop working.

## Next beta priorities

Bookmark and Repost are deferred. Preserve the Like/Unlike behaviour, accurate follow status, and uninterrupted playback during following. Run the [4.1.1 checks](TESTING.md#verify-411-beta) on starting and fetched clips. Review the undocumented web-client requests for follow changes and for likes on fetched clips before release.

## Before distributing the extension

Confirm separately what permission covers for the original Chrome code and icons, including public GitHub hosting and Mozilla distribution. Retain any required notices. If permission covers the code but excludes the icons, replace them with original assets before distributing a build. If the port cannot be redistributed, the behaviour above can guide an independent implementation using original code and assets. See the [public release checklist](TESTING.md#before-a-public-release) for the remaining release work.
