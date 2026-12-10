# Nitidus

<div align="center">
  <p><strong>Soft color. Clear time. A little liquid glass.</strong></p>
  <img src="watchface/src/main/res/drawable-nodpi/preview.png" width="340" alt="Nitidus liquid-glass Wear OS watch face preview">
  <p><em>One watch face, styled your way.</em></p>
</div>

Nitidus is a digital watch face for Wear OS, built with Watch Face Format. Its oversized vertical clock uses refracted glass-style digits over a softly colored background, with four compact activity slots along the side.

## Make it yours

Use the watch face's **Customize** screen to choose:

- **16 color palettes** for the background and accents
- **Clock styles:** liquid glass, System, Outfit, Manrope, Space Grotesk, DM Sans, or Plus Jakarta Sans
- **Activity typography** with nine font treatments
- **Four activity slots:** date, month and day, steps, heart rate, battery, notifications, moon phase, weather, or off
- **Display details:** step ring, seconds dot, tilt shine, charging glow, and always-on date and battery

The heart-rate slot shows `--` when the watch has no current reading. Weather depends on Wear OS weather data being available.

## Build and run

1. Open the project root in Android Studio. The root is the folder containing `settings.gradle.kts`.
2. Let Gradle sync, then run the `watchface` module on a Wear OS emulator or watch.

You can also build the debug APK from the project root:

```powershell
./gradlew.bat :watchface:assembleDebug
```

This project uses Watch Face Format version 2 and requires Android API 34 or newer.

## Regenerate the design assets

The Python generator creates the glass artwork and writes the Watch Face Format XML into the watch module's resources.

```powershell
py -m pip install numpy scipy pillow
py make_watchface.py
```

Run those commands from the project root. The generator downloads its bundled font files when they are missing, so it needs network access the first time. After it finishes, sync Gradle and run the watchface module again.

## Project map

```text
make_watchface.py                         Artwork and watchface XML generator
watchface/src/main/res/raw/watchface.xml  Watch Face Format layout and settings
watchface/src/main/res/drawable-nodpi/   Generated backgrounds, digits, and preview
watchface/src/main/res/font/             Bundled font files
```
