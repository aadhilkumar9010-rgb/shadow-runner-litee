# SHADOW RUNNER — Godot Android starter

This is a first playable 3D prototype. It uses procedural primitive meshes, so it does not yet contain a production-quality scanned/rigged hero or finished art.

## Open on Android
1. Install **Godot Engine Editor** from the official Godot download page / Android editor listing.
2. Extract this ZIP into a folder on your phone (for example `Documents/ShadowRunner`).
3. In Godot, choose **Import** / **Scan**, then select the extracted `project.godot`.
4. Open `scenes/Main.tscn` and press **Run Project**.
5. If asked to import assets, allow it.

## Controls
- Swipe left/right: change lanes
- Swipe up: jump
- Swipe down: slide
- Tap left/right side: change lanes
- After game over: tap to restart

## Important
- This is a prototype, not a finished Play Store release.
- Replace the placeholder hero with a properly modelled, rigged and animated character inspired by the supplied portrait. Do not use a direct face scan without checking consent and privacy.
- Add original environment models, sound, menus, pause/settings, accessibility, save data, performance profiling, device testing, privacy policy and store assets before release.
- For Android export, install matching Godot export templates and configure Android SDK/JDK as required by the Godot version. The Android editor may have limitations on some devices; export can also be done later on a computer or compatible cloud build setup.
- Start with the Compatibility renderer for broad mobile support. Use baked lighting, low-poly LODs, compressed textures and limited real-time shadows.
