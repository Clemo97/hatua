# Hatua

**Run analysis from the files your watch already exports.**

Hatua is a free iPhone and iPad app that opens `.fit`, `.tcx` and `.gpx` run files and turns them into pace charts, kilometre splits, heart-rate zones, cadence, elevation and a route map. Everything is computed on the device: no account, no server, no ads, no tracking. *Hatua* is Swahili for "step".

![Platform: iOS 16+](https://img.shields.io/badge/platform-iOS%2016%2B-blue)
![Swift 5](https://img.shields.io/badge/Swift-5-orange)
![SwiftUI](https://img.shields.io/badge/UI-SwiftUI%20%2B%20Swift%20Charts-informational)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen)

**[Get Hatua on the App Store](https://apps.apple.com/app/hatua/id6830736225)** (live since November 2026) · [Website](https://clemo97.github.io/hatua/) · [Privacy policy](https://clemo97.github.io/hatua/#privacy) · [Terms](https://clemo97.github.io/hatua/#terms)

<p align="center">
  <img src="docs/screenshots/02-heart-rate-splits.png" width="200" alt="Heart-rate chart and kilometre splits">
  <img src="docs/screenshots/03-pace.png" width="200" alt="Rolling pace chart and kilometre splits">
  <img src="docs/screenshots/04-elevation-cadence.png" width="200" alt="Elevation and cadence charts">
  <img src="docs/screenshots/05-route-zones.png" width="200" alt="Route map and time in heart-rate zones">
</p>
<p align="center"><sub>Heart rate and splits · Pace · Elevation and cadence · Route and time in zones<br>Screenshots show the bundled sample half marathon.</sub></p>

## What it does

- **Pace and splits.** A 30-second rolling pace chart and kilometre splits, with the average heart rate for each kilometre.
- **Heart-rate zones.** Time spent in five zones (Recovery, Easy, Tempo, Threshold, Max). The boundaries are yours to set.
- **Cadence and elevation.** Steps per minute, normalised across file formats, and smoothed elevation gain.
- **Route map.** An interactive Apple Maps view with the track drawn on it.
- **Imports from the Files app.** iCloud Drive, Google Drive and other storage apps all show up there. Pick several files at once; one bad file doesn't stop the rest.
- **No double counting.** The same run exported as a `.fit` and a `.gpx` appears once, and Hatua keeps the more detailed copy.
- **Try a sample run.** A bundled half marathon lets anyone explore the app without any files.
- **Private by design.** Runs stay on the device. Swipe a run to delete it, or erase everything from Settings.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01-welcome.png" width="240" alt="First-run screen with Import a run and Try a sample run"></td>
    <td align="center"><img src="docs/screenshots/06-settings.png" width="240" alt="Settings with editable heart-rate zone boundaries"></td>
  </tr>
  <tr>
    <td align="center"><sub>First launch: import a file, or try the sample run</sub></td>
    <td align="center"><sub>Settings: set your own heart-rate zones</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    F[".fit / .tcx / .gpx<br/>from the Files app"] --> D{"Detect format<br/>from content"}
    D -->|FIT| FD["FitDecoder<br/>binary decoder"]
    D -->|TCX / GPX| XD["TrackXMLParser<br/>XMLParser based"]
    FD --> T["ParsedTrack"]
    XD --> T
    T --> M["RaceMath<br/>distance, pace, splits,<br/>zones, elevation, cadence"]
    M --> W["Workout"]
    W --> A["AppModel<br/>merge duplicates,<br/>JSON cache"]
    A --> U["SwiftUI · Swift Charts · MapKit"]
```

1. **Read.** Picked files arrive as security-scoped URLs and are read through `NSFileCoordinator`, so files that live in iCloud Drive or Google Drive are downloaded first. Parsing runs off the main thread.
2. **Detect.** The format comes from the file's content (the `.FIT` signature at bytes 8 to 11, or a TCX or GPX root element), not its extension. A zip archive, an HTML download or an empty file gets an error that says what the file actually was.
3. **Decode.** A FIT decoder reads the binary format and an `XMLParser`-based parser reads TCX and GPX. Both produce the same normalised track.
4. **Analyse.** Distance, pace, splits, zone times, elevation gain and cadence are computed from the track.
5. **Store and merge.** The same start time counts as the same run. If two copies collide, the one with more samples wins; on a tie the newer copy replaces the old one. The library is cached as JSON in the app's private storage.
6. **Show.** SwiftUI views draw the charts with Swift Charts and the route with an `MKMapView` polyline.

## Engineering notes

- **A FIT decoder written from the spec, no libraries.** About 270 lines of pure Foundation. It handles definition and data messages, both byte orders, compressed-timestamp headers and developer fields, drops FIT's "invalid value" sentinels, and keeps whatever decoded cleanly from a truncated or damaged file.
- **GPS jumps don't inflate distance.** Distance is a haversine sum, but a segment that implies more than 7 m/s contributes nothing, so a bad fix in a tunnel or between buildings can't add a phantom kilometre.
- **Honest splits.** The moment a run crosses each kilometre is interpolated between GPS samples. Runs without a route, such as treadmill runs, fall back to the watch's own distance.
- **Cadence units are normalised.** FIT and most TCX files store strides per foot (a 165 spm runner reads about 82), while some GPX exports already store steps per minute. For running and walking, a median below 110 means per-foot, so the values are doubled. Cycling cadence is left alone.
- **Elevation gain ignores noise.** Altitude is smoothed with a 15-sample moving average before the ascents are summed.
- **Charts that stay readable.** Pace is plotted as negative seconds per kilometre so that faster reads upward, and its axis is clamped to 0.7x to 1.6x of the median pace, so a few stop-and-go samples can't stretch it while a real surge or fade still shows. The elevation axis hugs the run's own range, so a +145 m run at 1,700 m altitude isn't drawn as a flat block.
- **Tested without Xcode.** The importer is plain Foundation, so a small harness compiles it on macOS or Linux and runs about 40 assertions against one real half-marathon export in its FIT, TCX and GPX versions. It checks each format, that the three versions dedupe to one run, that misnamed files are still detected from their content, and that bad input produces a precise error.
- **Private by construction.** Hatua makes no network requests of its own (the map is rendered by Apple Maps), has no analytics or third-party SDKs, and ships an Apple privacy manifest.
- **Release pipeline as code.** The App Store listing text, screenshots and review notes are versioned, and fastlane lanes validate, build, upload to TestFlight, update the listing and submit for review through an App Store Connect API key.
- **Optional Huawei Health sync, built and switched off.** OAuth 2.0 sign-in with `ASWebAuthenticationSession` (no vendor SDK), a client for the Health Kit REST APIs, tokens in the Keychain and automatic token refresh. It sits behind a build-time flag until Huawei approves the Health Kit scopes.

## Tech stack

| Area | Choice |
|---|---|
| Platform | iOS 16+, iPhone and iPad, Swift 5 |
| UI | SwiftUI (`NavigationStack`), Swift Charts, MapKit (`MKMapView` wrapper) |
| Parsing | Custom FIT binary decoder; Foundation `XMLParser` for TCX and GPX |
| Storage | JSON file in Application Support; `UserDefaults` for zone settings; Keychain for tokens |
| Dependencies | None. No Swift packages |
| Logging | `OSLog`, with a per-stage import log for diagnosing odd files |
| Release | fastlane with an App Store Connect API key |
| Website | GitHub Pages: privacy policy, terms and the OAuth bridge page |

## Roadmap

- Huawei Health cloud sync: built, waiting for Huawei to approve the Health Kit scopes.
- "Open in Hatua" from the share sheet, so a file opens without the Files picker.
- Per-split elevation gain.

## About this repository

This repository holds the Hatua website, published at [clemo97.github.io/hatua](https://clemo97.github.io/hatua/) (`index.html` has the privacy policy and terms, and `auth/callback.html` is the OAuth redirect page), and this overview. The app's source code is in a private repository.

---

Hatua is an independent app. It is not affiliated with, sponsored by or endorsed by Huawei, Garmin, Apple or any watch or fitness-platform maker. Heart-rate zones and other figures are estimates drawn from your files and are not medical advice.
