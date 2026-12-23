# Ice Fishing Analyzer — Android starter project

This is a buildable Android Studio starter project for logging the five visible result categories:

- White Leaf
- Blue Leaf
- Lil Blues
- Big Oranges
- Huge Reds

## Current scope (v0.1)
- Runs as a native Android app (minimum Android 6.0 / API 23).
- Lets the user record each observed round result.
- Shows counts, percentages, recent history, and the most frequent historical category.
- Does **not** capture another app's screen or automatically recognize wheel results yet.

## Build an APK
1. Install Android Studio (with Android SDK Platform 35).
2. Open this folder in Android Studio.
3. Allow Gradle sync and install any requested SDK components.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio will show the generated APK location, normally `app/build/outputs/apk/debug/app-debug.apk`.

## Important next development step
Automatic recognition needs sample screenshots or short recordings from the actual game, including examples of the result display for all five categories. The wheel screenshot alone is not enough to reliably train/validate recognition, and a random wheel's next result cannot be guaranteed. A later version can add Android MediaProjection screen capture and image classification after the result area and visual states are confirmed.
