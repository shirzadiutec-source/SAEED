# PILOT & ATC Information Center — Flutter MVP UI

## Target platforms
This project is planned for all three platforms from the beginning:
- Android
- iOS (iPhone and iPad)
- Web

Flutter lets us maintain one shared application codebase and a consistent design across these platforms. The current UI source is shared; platform-specific build folders and final signing/build steps are generated and configured during setup.

## Included screens
- Home dashboard
- Weather: METAR / TAF / SIGMET / Map layout and bilingual interpretation placeholders
- NOTAM: Airport / FIR / Route layout
- Reference Center: document categories
- Daily Updates
- Store (Coming Soon)
- Favorites
- Settings

## Important
This is a UI prototype, not a live operational information service. It does NOT yet fetch live METAR, TAF, SIGMET or NOTAM data. Live feeds will only be enabled after validating authoritative sources, Iran coverage, access permissions, timestamps and update reliability. Original reports must remain visible alongside separate English and Persian interpretations.

## Setup and build
Install the Flutter SDK first.

### Android
1. Install Android Studio and the Android SDK.
2. From this directory run `flutter create .` if platform folders are not present.
3. Run `flutter pub get`.
4. Test with `flutter run`.
5. Build with `flutter build apk --release`.

### iOS
1. A Mac computer with Xcode is required for the standard iOS build, simulator testing, signing and App Store submission.
2. On the Mac, install Xcode and the iOS toolchain, then run `flutter doctor`.
3. From this directory run `flutter create .` if the iOS platform folder is not present.
4. Run `flutter pub get`.
5. Test on an iPhone simulator or a connected iPhone with `flutter run`.
6. Create a release build with `flutter build ipa --release` after configuring the Apple Developer signing settings.

We can continue designing and implementing the shared Flutter code without owning a Mac. However, final iOS compilation, signing and device/App Store validation require access to macOS with Xcode (locally or through a suitable build service).

### Web
1. Enable the web target if needed with `flutter config --enable-web`.
2. Run `flutter build web --release`.

## Next milestones
1. Refine the responsive interface for phone, tablet and desktop browsers.
2. Build a secure administrator panel for daily updates and PDF library uploads.
3. Add database and file storage.
4. Integrate and validate weather sources.
5. Establish official NOTAM access for Iran and international coverage.
6. Add push notifications, saved favorites and production security.
7. Test Android, iOS and Web separately before release.
