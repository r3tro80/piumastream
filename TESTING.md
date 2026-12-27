# Validation — piumaStream 1.2.0

## Completed before packaging

- Release source is the approved 1.2.0 test package. The only application-source change during final packaging is the X-Plex-Version identification header, aligned from 1.1.0 to 1.2.0. All playback code and vendor binaries are byte-for-byte unchanged. The full Apache License text was added alongside the upstream HLS.js notice.
- The test package was exercised in Chromium 158 with simulated config.php, languages.php and Plex responses and external HTTP requests blocked.
- Actual H.264 HLS playback through both the TV player and the Plex player using a local fixture; simulated Plex resume offset, decision endpoint, PAUSED/PLAYING/STOPPED timeline and transcode STOP.
- All ten theme palettes and real local WOFF2 loading on Chromium; dynamic logo colors, five languages and five tested viewports. Resume dialog, poster corner and clock were checked.
- No external HTTP requests during initialization and playback of local content with no remote URLs configured. A simulated unavailable external playlist did not prevent the local channel from remaining available.
- Source packages were integrity-checked at the time of download. Final packaging verifies all vendor SHA-256 checksums, local HTML/CSS asset references, inline JS syntax, XML translation IDs, clean example configuration and matching runtime files in the two ZIPs.
- Maintainer reported that the tested 1.2.0 package works correctly; device-level test details were not independently recorded.
- The 1.1.0 reference screenshots and real Echo Show photos are retained, labeled as reference imagery; no new screenshots are implied.

## Deployment checks

1. Back up the current installation, including the private config.xml; install only on a trusted LAN or VPN.
2. On a PHP-enabled server, check a clean install in a separate directory and confirm the existing selection, configuration and saved credentials are preserved during upgrade from 1.1.0. No XML migration is needed.
3. On Amazon Silk and your regular browsers, verify Plex browse/search/resume/restart, countdown and autoplay, audio/subtitles, TV channels, full-page fullscreen, theme live preview and mobile touch layout. Test the optional private Plex SVG and plain PLEX fallback if applicable.
4. Block only the client's Internet access while retaining LAN access to the application and Plex; reload without cache and test local playback and fonts. Remote services may fail. An optional unreachable TV playlist can delay startup by up to eight seconds.
5. Verify direct HTTP access to config.xml and backups is denied on the actual web server.
6. Review authorization to publish third-party artwork/media visible in reference screenshots and photos.
7. Verify standalone launch if used; no service worker caches media, configuration or credentials.

The automated playback checks used a simulated Plex server, not a live real-world Plex server, and did not emulate Amazon Silk. Actual device compatibility and server configuration remain installation-dependent. See SECURITY.md.
