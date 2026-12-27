# Publication checklist — piumaStream 1.2.0

- Back up the existing repository and private installation. Use the existing repository and history; do not overwrite or recreate .git.
- Extract the GitHub package into the local repository, preserving .git and any private files outside the public tree. Never commit config.xml, backups, logs, private SVG fragments, tokens or private URLs.
- Check staged changes in GitHub Desktop. The 1.2.0 index must match the approved test package except for the X-Plex-Version identification header; vendor binaries must match byte-for-byte. Retain all licenses and checksums.
- Commit with summary `Release v1.2.0 – Local dependencies and playback refinements` and push.
- Check English and Italian GitHub Pages on main /docs, site links and the sitemap. The gallery is retained from 1.1.0 and labeled accordingly; review rights to publish images.
- Create tag `v1.2.0` on the pushed commit and release title `piumaStream 1.2.0`. Use RELEASE-NOTES.md for the description.
- Attach only `piumaStream-v1.2.0.zip` (the installer; not the repository package). Publish as a stable release, not a prerelease, after review.
- Keep prior release tags and assets unchanged. Check that the release download and documentation are accessible. No private configuration is distributed.
