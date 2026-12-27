# Third-party notices

The MIT license of piumaStream applies to its original code. Redistributed dependencies retain their respective licenses.

| Component | Pinned distribution version | License | Source |
|---|---|---|---|
| HLS.js | 1.7.5 | Apache-2.0 | https://github.com/video-dev/hls.js/releases/tag/v1.7.5 |
| Barlow | Fontsource 6.0.0 | OFL-1.1 | https://www.npmjs.com/package/@fontsource/barlow/v/6.0.0 |
| Viga | Fontsource 6.0.0 | OFL-1.1 | https://www.npmjs.com/package/@fontsource/viga/v/6.0.0 |
| Manrope | Fontsource 6.0.0 | OFL-1.1 | https://www.npmjs.com/package/@fontsource/manrope/v/6.0.0 |
| Space Grotesk | Fontsource 6.0.0 | OFL-1.1 | https://www.npmjs.com/package/@fontsource/space-grotesk/v/6.0.0 |
| IBM Plex Sans | Fontsource 6.0.0 | OFL-1.1 | https://www.npmjs.com/package/@fontsource/ibm-plex-sans/v/6.0.0 |
| Inter | Fontsource 6.0.0 | OFL-1.1 | https://www.npmjs.com/package/@fontsource/inter/v/6.0.0 |
| Roboto | Fontsource 6.0.0 | OFL-1.1 | https://www.npmjs.com/package/@fontsource/roboto/v/6.0.0 |

HLS.js distribution and source map are copied without changes from the official npm package. The WOFF2 font binaries are unchanged from Fontsource; the corresponding @font-face rules are concatenated and their URLs rewritten to local paths. Viga has only the regular weight (400). Original license files, including font copyright notices, are preserved individually in the component folders. The full Apache License 2.0 text is also supplied as `assets/vendor/hls/Apache-2.0.txt` alongside the upstream HLS.js copyright notice. Registry URLs, integrity hashes and file SHA-256 checksums are recorded in `assets/vendor/dependencies.json`.

No runtime npm install or build step is required. The source URLs above are documentation, not runtime dependencies.
