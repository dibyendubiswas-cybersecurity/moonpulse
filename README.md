# 🌙 MoonPulse

**Offline, audio-reactive moon visualizer for Android and Windows.**

MoonPulse uses a moon image and radial white audio bars to create a music-responsive display.

## Highlights
- Responsive radial audio spectrum with adjustable sensitivity, glow, bar length, and moon size
- Android live wallpaper and local music player
- Windows desktop system-audio visualizer and fullscreen mode
- ON/OFF toggle and local-first operation

## Tech stack
**Android:** Java, Android SDK, Gradle  
**Windows:** C#, WPF, .NET, NAudio

## Build from source
Android: open the `android` directory in Android Studio and build the APK.  
Windows: open `windows/MoonPulse/MoonPulse.csproj` with the .NET SDK on Windows and run `dotnet build`.

## Compatibility & safety
Spotify, YouTube, and Brave capture depends on operating-system and app restrictions. Android lock-screen behavior requires testing on a physical device. Windows secure sign-in screens cannot be replaced by custom visualizers. The prototype is not independently security audited; **do not disable Play Protect, Samsung Auto Blocker, or Windows Smart App Control** to run it.

## Status
Early prototype — device testing and signed releases are planned.

## Roadmap
- [ ] Publish source and reproducible build instructions
- [ ] Verify Samsung device compatibility
- [ ] Add CI builds and checksums
- [ ] Add demo video and screenshots

*Personal learning and portfolio project.*