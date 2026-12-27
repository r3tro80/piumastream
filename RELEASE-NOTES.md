# piumaStream 1.2.0

piumaStream now bundles its playback library and theme fonts locally. The interface and local HLS playback no longer require external CDNs, while retaining the same configuration, five languages and ten themes.

## Highlights

- **Local dependencies:** HLS.js 1.7.5 and the seven WOFF2 font families are included, with their original licenses. No runtime npm installation or build required.
- **New resume dialog:** a centered, themed prompt with a configurable countdown, Resume from and Start over. The next-episode countdown remains in the player toolbar.
- **Dynamic branding:** the feather and Stream text now adopt the active theme accent, including live theme preview.
- **Poster refinement:** restored the sharp bottom-right corner of poster artwork and the folded-corner contextual menu.
- **More resilient startup:** optional M3U playlist download timeout of eight seconds when a remote source is unavailable.
- **Maintenance:** removed superseded resume controls and updated documentation in English and Italian.

## Installation and upgrade

Download `piumaStream-v1.2.0.zip` and extract it to a PHP-enabled web server (PHP 8.2 recommended). When updating from 1.1.0, back up your installation, preserve your private `config.xml`, copy the complete `assets/vendor/` directory and reload without cached files. No configuration migration is required.

The PHP application and local Plex server must remain reachable. Remote TV streams, playlists, external logos, Plex account services and metadata may still require Internet access. For trusted private networks only.

See `README.md`, `SECURITY.md`, `CHANGELOG.md` and `THIRD-PARTY-NOTICES.md` for details.

piumaStream is an independent open-source project, not affiliated with or endorsed by Plex or Amazon. The original code is MIT-licensed; bundled third-party dependencies retain their own licenses.
