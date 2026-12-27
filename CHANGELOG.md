# Changelog

## 1.2.0 — Local dependencies and playback refinements

### Added
- Bundle stable HLS.js 1.7.5 locally with its Apache-2.0 license, unchanged distribution and source map.
- Bundle seven WOFF2 font families (Fontsource 6.0.0) with OFL-1.1 licenses, system font fallbacks and dependency checksums.
- Centered theme-aware resume dialog with configurable countdown, Resume from saved position and Start over.

### Changed
- Remove remote HLS.js and Google Fonts CDN references from the application; local-network operation no longer depends on those external services.
- Apply the selected theme accent to the feather and Stream text, including live theme preview; preserve the official logo, favicon and app icons.
- Move resume controls out of the player toolbar while leaving the next-episode countdown unchanged.
- Limit optional M3U playlist download and body reading to eight seconds.
- Restore the sharp bottom-right corner of poster artwork and the folded-corner menu.
- Update the English and Italian documentation, GitHub Pages and third-party notices.

### Fixed
- Prevent duplicate or stale resume actions; cancel pending playback when the resume dialog is dismissed.
- Remove obsolete resume toolbar CSS and JavaScript.

No configuration migration is required when upgrading from 1.1.0. Remote media and other configured online services may still require Internet access.

## 1.1.0 — piumaStream rebrand

- Original cyan feather identity, new app icon and favicon, project web manifest.
- New default graphite and soft cyan theme; Plex color theme retained as a secondary option, with existing theme selections preserved.
- Persistent piumaStream wordmark followed by the contextual title and status; private optional Plex SVG via reserved TVG-ID with a plain-text fallback.
- Unified SVG logo identifiers and new configuration root `piumastreamConfig`, with language and theme first.
- Third-party service references are plain text by default; independent project attribution in five languages.
- Full-page fullscreen control and translated labels.
- Compact folded poster corner with graphite shading, soft shadow, black/accent watch state and a 44 px hit target independent of its 48 px artwork; help cursor on desktop.
- New screenshots across three themes, responsive layouts and real Echo Show photographs; configuration values redacted.
- Updated English and Italian documentation and GitHub Pages website.


## 1.0.0 — initial public release

- Five interface languages and XML translator template.
- Plex locale headers for supported metadata and stream labels.
- Prefer localized stream descriptions over custom track names.
- Localized section counts and symmetric middle-dot separators.
- Includes existing playback, browsing, watch-state, library refresh, TV and theme features.
- Public packaging: clean example configuration, documentation and Git ignore rules.

- Browser title updated to Plex & TV.

See TESTING.md for validation scope and outstanding clean-install checks.
