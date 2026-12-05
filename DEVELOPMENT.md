# Development while permission is pending

Keep the existing 4.0.1 beta checkout in local Git with no push remote. Use this private GitHub repository for project notes, a bug backlog, and original work that does not include material from the Chrome extension. Do not push the port's source, history, patches, original icons, or packaged builds (including XPIs and ZIPs). A private repository is not the same thing as local storage.

## Keep the two checkouts separate

- In the beta checkout, run `git remote -v` before committing or pushing anything. If it is not already a Git repo, `git init` gives it local history without creating a remote. Review what you stage; do not commit session data, debug captures with credentials, or build archives.
- Use a separate clone of this repository for shareable work. Do not connect the local beta checkout to it by adding a remote or by merging the beta's history.
- If the developer grants permission, check that it covers GitHub hosting as well as any intended public source release and Mozilla distribution. Confirm what is covered separately for the code and icons, and retain any required notices. If the icons are not covered, replace them with original ones before uploading a build that includes them.
- If permission is unavailable, use the behaviour spec below for an independent implementation. Do not reuse the port's code, assets, or patches.

## Next beta decisions

1. **Make repost deliberate.** Keep one-handed controls, but require an explicit selection to repost. While a shortcut sequence is incomplete, it must not trigger a public repost. Verify that a cancelled bookmark gesture leaves the post unchanged.
2. **Keep actions tied to the chosen clip.** Once an action is committed, moving to another clip must not change its target. A failed action should identify the affected post and let the viewer continue.
3. **Keep timeline playback usable when recommendations fail.** Start Related Videos from the clicked clip, preserve backward navigation within the session, and keep Timeline Slideshow available separately. A recommendation failure should not move the viewer to an unrelated clip without explanation.

Use the [desktop Firefox checklist](TESTING.md) for live tests. For GitHub notes, capture the expected and actual behaviour rather than copying source, request headers, credentials, or private account data.
