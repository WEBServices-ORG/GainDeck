# GainDeck

<img src="https://webservices-org.github.io/GainDeck/assets/gaindeck-icon.png" alt="GainDeck app icon" width="128" height="128">

Scan your music, review loudness and peaks, and write ReplayGain tags for more consistent playback in compatible players. A native Mac app powered by [rsgain](https://github.com/complexlogic/rsgain). A WEBServices product.

**GainDeck 1.0.2 requires Apple Silicon and macOS 27.2.1 or later.** The installer is signed with Developer ID and notarized by Apple.

GainDeck uses the **ReplayGain 2.0** loudness-tagging standard.

[Download the Apple Silicon DMG](https://github.com/WEBServices-ORG/gaindeck/releases/download/v1.0.2/GainDeck-1.0.2-arm64.dmg) · [Release notes, checksums and engine sources](https://github.com/WEBServices-ORG/gaindeck/releases/tag/v1.0.2)

Earlier macOS versions can use [GainDeck 1.0.1](https://github.com/WEBServices-ORG/gaindeck/releases/tag/v1.0.1) (macOS 26 or later) or [GainDeck 1.0.0](https://github.com/WEBServices-ORG/gaindeck/releases/tag/v1.0.0) (macOS 13 or later). In Custom Mode, analyze files before choosing to write or remove ReplayGain tags.

[Website](https://webservices-org.github.io/GainDeck/) · [Releases](https://github.com/WEBServices-ORG/gaindeck/releases) · [Report an issue](https://github.com/WEBServices-ORG/gaindeck/issues) · [Privacy](https://webservices-org.github.io/GainDeck/privacy.html)

## Support

- [Sponsor on GitHub](https://github.com/sponsors/WEBServices-ORG) or [support via PayPal](https://www.paypal.com/ncp/payment/VRVYW4BB3CH3L)
- [Email support](mailto:beacons_mobile_9k@icloud.com)
- [Report a bug or suggest an improvement](https://github.com/WEBServices-ORG/gaindeck/issues)

## Scan first, tag when ready

1. **Choose your music.** Use Custom Mode to select individual tracks or folders.
2. **Check loudness first.** Set Tag mode to **Scan only (no tag writing)** to measure your music without changing tags. Enable tabular output to inspect loudness, gain, and peak values in the output log.
3. **Write tags when ready.** Select the tag-writing mode when you are ready to apply ReplayGain metadata. Audio is not re-encoded. Your player must support ReplayGain and have it enabled to use those tags.

Easy Mode handles album-library folders with presets and scan/tag options; check the selected options before running it. Try a copied album before processing your library.

[View the enlarged Tag mode control and workflow on the website](https://webservices-org.github.io/GainDeck/).

## Screenshots

Custom Mode provides track analysis and tagging controls.

<img src="https://webservices-org.github.io/GainDeck/assets/gaindeck-custom-20261113-720p.png" alt="GainDeck Custom Mode with Tag mode set to Scan only (no tag writing)" width="640">


| Easy Mode | Settings |
| --- | --- |
| ![GainDeck Easy Mode: album folder selection and scan options](https://webservices-org.github.io/GainDeck/assets/gaindeck-easy-20261113-720p.png) | ![GainDeck Settings: audio engine and app updates](https://webservices-org.github.io/GainDeck/assets/gaindeck-settings-20261113-720p.png) |
| Choose an album folder, select a preset, and check scan/tag options. | Manage the audio engine and app updates. |

## Downloads and sources

GainDeck is free to download. The app source code is private. Releases include the third-party engine source archive and notices.

ReplayGain needs a compatible player with the feature enabled. Test on a copied album before processing a library.

## More from WEBServices

[Update Shelf](https://webservices-org.github.io/Update-Shelf/) · [YomVezman](https://webservices-org.github.io/YomVezman/)
