# SlotTuning regional defaults

[mj662/SlotTuning](https://github.com/mj662/SlotTuning) distributes initial radio
and podcast presets for Best Clock Radio (Paid and Free), Beautiful Clock Radio,
and Analog Clock Radio. One app release containing the updater is required.
Later preset publications, including new countries, require no app release.

## App behavior

- Only new installations enroll. An app upgrade never replaces existing users'
  buttons, even if they happen to match old defaults.
- The app immediately loads its bundled presets and checks GitHub asynchronously.
  Launch, playback and alarm startup never wait for the network.
- The request uses the device's Region country code, without GPS or IP lookup.
  It is independent of the bundled-country list and interface language. A device
  set to Romania checks `RO` even if no Romanian plist is bundled.
- `manifest.json` selects that country's set, or `default` when absent. A missing
  manifest, offline connection, timeout, bad hash or invalid payload retains the
  bundled defaults. Incomplete setup retries at the next cold launch.
- A valid response replaces only unchanged initial buttons. Renamed, reprogrammed,
  cleared or progressed podcast presets remain untouched. Playing/pending media
  and buttons referenced by saved or currently edited radio alarms are protected.
  An active alarm defers the update until another cold launch.
- The model changes on main and refreshes the phone/iPad and CarPlay. Presets and
  setup completion are saved in one atomic local plist. Initial enrollment is
  also atomic, so an interrupted first launch remains eligible for retry.
- A successful setup finishes the check. Subsequent launches preserve the user's
  configuration. This is initial-default delivery, separate from station stream
  recovery and Pro's existing URL updates. No purchase/programming rights change;
  Free's locked buttons can receive defaults and remain programming-locked.
- Screenshot builds and retired Beautiful products are excluded.

## Publication format

The public `slotTunings-XX.plist` files contain **value-only** records, not the
app's older NSKeyedArchive blobs. Each has format `1`, a country code, and nine
radio/podcast records. `slotTunings.plist` is the general fallback, country
`default`. Podcast caches contain up to three valid titled episodes and no
listening history; normal feed refresh obtains the remaining episodes.

The manifest maps country codes to SHA-256, exact byte count, and the friendly
filename. Apps fetch `presets/<sha256>.plist`, so an older cached manifest cannot
accidentally fetch a newer mismatched file. Retain previously published hashed
payloads. HTTPS downloads reject redirects and other hosts, stop above 64 KiB
for the manifest / 1 MiB for a payload, and have bounded network timeouts.
Payloads are fully validated before any saved button changes. Network data never
enters NSKeyedUnarchiver and cannot name arbitrary model classes or properties.

## Updating defaults or adding a country

Maintain station permissions, promotion offers and assignment history in the
shared Approved Stations workbook. Follow the app repository's normal regional
preset tooling (`sync_promoting_stations.py`, `promotion_rotation.py`,
`build_regional_presets.py`). These public defaults do not establish permission
to stream a station or prove that branding/website conditions are implemented.

In a trusted local app-source checkout:

```sh
python3 Tools/Localization/build_regional_presets.py --check
python3 Tests/RemotePresets/run_tests.py
python3 Tools/Localization/publish_remote_presets.py \
  --output /private/tmp/SlotTuning-next-publication
```

Review the prepared plists, especially station identities, stream URLs, saved
names and promotion positions. To add Romania, provide reviewed native defaults
as `slotTunings-RO.plist` in the source directory before preparing the export.
The exporter discovers new two-letter country filenames; no app country-list or
resource-membership update is needed for remote delivery. New countries still
need all nine default records. Include podcasts in every set. Verify station
playback and podcast episode audio before publication. CW, SX and BQ have
separate remote presets. The obsolete `slotTunings-AN.plist` is excluded.

Publish with the GitHub connector or the authenticated GitHub CLI. The CLI helper
requires a **fresh empty output directory** and the reviewed trusted SlotTuning
`main` SHA from the last publication record:

```sh
python3 Tools/Localization/publish_remote_presets.py \
  --output /private/tmp/SlotTuning-reviewed-publication \
  --publish --expected-head REVIEWED_40_CHARACTER_MAIN_SHA
```

The helper performs no Git fetch, pull, merge or remote-code execution. It stops
if the remote tip differs from the supplied trusted SHA, creates a commit with
that parent, and advances `main` with force disabled. Files and manifest publish
together; previous immutable payloads remain in the base tree. Record the new
publication SHA in the app checkout's `RemotePresets.publication.json`.
An unexpected remote commit requires provenance and complete inert-diff review
and Mark's authorization under the project rules; do not simply copy its SHA.

Mexico's current button 1 displays **DOWNTOWN**, retaining Downtown Tulum Radio's
full brand and website in the station details. Romania is a tested new-country
scenario, not a published Romanian station lineup.
