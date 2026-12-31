# expo-widgets fails to set up with SwiftPM on Expo SDK 59

A new blank SDK 59 app (`expo-template-blank@next`) plus `expo-widgets`. iOS only, needs a Mac with Xcode.

```sh
npm ci
npx expo prebuild -p ios --clean
```

**Expected:** SwiftPM setup finishes.

**Actual:** SwiftPM setup fails:

```
[expo-spm-plugin] Expo modules built from their own Package.swift compile against ExpoUIHeaders.xcframework, but no precompiled ExpoUI (@expo/ui) is linked to check those headers against.
```

To see it pass without expo-widgets, add this to `package.json` and run the prebuild again:

```json
"expo": {
  "autolinking": {
    "exclude": ["expo-widgets"]
  }
}
```
