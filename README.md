# Scientific Calculator

A mobile scientific calculator, packaged as an Android app (APK) and an iOS app.

**Download page:** https://eferurhobo.github.io/scientific-calculator/

## Features
- Normal and scientific keypads: trig (degrees or radians), logs, powers, roots, factorials, nCr/nPr, memory and Ans
- 57 maths, money and physics formulas that solve for any variable, plus 20 physical constants
- Add your own formulas and pin favourites as shortcut buttons
- History, light/dark themes, accent colours and key sizes

## Project layout
- `app/`: the calculator itself (one HTML file, plus icons and a web app manifest)
- `index.html`: the download page
- `resources/icon.png`: the app icon used to make every Android and iOS icon size
- `.github/workflows/build-apps.yml`: builds the APK and IPA on every push to `main` and publishes them as a GitHub release

## Store releases
- `store/RELEASE_SETUP.md`: one-time signing setup for Google Play and the App Store
- `store/LISTING.md`: store listing text, privacy answers and screenshot sizes
- `privacy.html`: the privacy policy, served at https://eferurhobo.github.io/scientific-calculator/privacy.html

## Build it yourself
Needs Node.js 24. For Android also Java 21 and the Android SDK; for iOS a Mac with Xcode.
```
npm ci
npm run android   # then: cd android && ./gradlew assembleDebug
npm run ios       # then open ios/App/App.xcodeproj in Xcode
```
