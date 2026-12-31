# Card Stack with Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/Card-Stack-with-Jetpack-Compose?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

A stack of four cards that tilts and spreads. Tap a card to lift it, or long-press and drag to rotate it.

<img src="https://media.giphy.com/media/lZwTmdDjuCCvJ7yHVA/giphy.gif" width="280" alt="Stack of four colored cards that tilts and spreads">

## How it works

- `animateFloatAsState` and `animateDpAsState` drive the tilt, offset and scale of the stack.
- `graphicsLayer` with `cameraDistance` gives the rotation its 3D look.
- `detectDragGesturesAfterLongPress` rotates a card around its Y axis.

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/cardstack/MainActivity.kt).

## License

[Apache License 2.0](LICENSE)
