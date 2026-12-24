# BLOCKSPOT 🏁

A car-spotting map for Android, styled after the classic Minecraft filled-map item.

## Current MVP
- Android app shell built with Kotlin + Jetpack Compose.
- Map screen using OpenStreetMap tiles in a Leaflet WebView.
- Pixelated, Minecraft-map-inspired map presentation with a no-label basemap and custom place-name overlays.\n- Default-on Villager Names mode: settlements and civic buildings get Minecraft-style names (e.g. Edinburgh → Enderburgh, council buildings → Villager Council). Toggle back to real names anytime.
- Add and browse car-spotting pins locally on the device.
- Search / locate controls and category filters.\n- Place labels are loaded from OpenStreetMap data as you zoom in; search still uses real-world place names.
- GitHub Actions workflow to build a debug APK.

## Build
Open this repository in Android Studio and run the `app` configuration, or use the GitHub Actions workflow.

The debug APK is uploaded as a workflow artifact after a successful build.

## Notes
- The map requires an internet connection for OpenStreetMap tiles.
- This first version stores sightings locally on the device; shared community sightings and accounts need a backend in a later phase.
- Map data © OpenStreetMap contributors.
