# Installation and build guide

## Android
1. Install Android Studio and the Android SDK.
2. Open the `android/` project folder.
3. Allow Gradle to synchronize and install required SDK packages.
4. Build a **debug APK** from Android Studio or run `./gradlew assembleDebug` in `android/`.
5. Install only after reviewing the app permissions and checking the APK with your device's protection tools.
6. Enable the live wallpaper through Android's wallpaper picker.

## Windows
1. Install the .NET 8 SDK on Windows.
2. From the repository root run `dotnet build windows/MoonPulse/MoonPulse.csproj -c Release`.
3. Run the generated app on your Windows desktop.

## Streaming services
Spotify, YouTube, and Brave audio capture is not guaranteed on Android. The app's built-in local player is the fallback. Windows desktop audio capture is supported by the system audio loopback API but can vary with audio routing.

## Security
Do not disable Google Play Protect, Samsung Auto Blocker, or Windows Smart App Control to run unsigned builds. There are no independently verified signed releases yet.
