# Breeze System UI / settings overlays

Runtime resource overlays (RROs) for Android TV SystemUI and TvSettings (one module
per subdirectory, each with its own AndroidManifest.xml and res/):

- `SystemUiOverlay` (`BreezeSystemUiOverlay`, target `com.android.systemui`): glass-dark
  system bar, sky accent TV volume dialog, and rounded dark recents cards.
- `TvSettingsOverlay` (`BreezeTvSettingsOverlay`, target `com.android.tv.settings`):
  glass-dark TwoPanel palette, sky-blue accent/brand/switch colors and readable text
  colors matching the Breeze launcher theme (`GLASS_DARK`).

SystemUI and TvSettings remain the stock LineageOS/AOSP components; only colors are
overlaid. Overlays are installed as vendor static overlays by the Pi 5 product makefile.
The Breeze home screen, setup wizard and phone remote use the Compose palette in
breeze-launcher (`BreezeTheme`/`BreezePalette`).
