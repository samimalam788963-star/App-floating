# Football Float AI — Android Studio source

Kotlin Android project with an accessibility floating START/STOP button, Android screenshot capture, a rough center-screen black/white visual heuristic, and a center tap when the heuristic does not detect a likely ball.

## Build
1. Extract the ZIP and open this folder in Android Studio.
2. Allow Gradle sync (AGP 8.7.3, Kotlin 2.0.21, compile SDK 35).
3. Install on Android 11+.
4. Open the app and enable its accessibility service in Android Settings.
5. Open your target app and use the floating START/STOP button.

## Important limitations
This is a starter implementation, not a reliable trained AI model. It checks only a small region at the screen center; it does not search every point on the screen or follow moving icons. Its black/white heuristic can misclassify other graphics. The tap is at screen center, not at an arbitrary detected empty location. Capture/gestures may be restricted by protected apps. Test only where automation is allowed. No prebuilt APK is included.
