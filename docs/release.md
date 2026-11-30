# Release Elfton Remote (app_remote) — ruční kroky

Tag `v*` spustí tři workflowy: `release.yml` (Windows přehrávač), `release-android.yml`
(podepsané APK + AAB jako `ElftonRemote-<tag>-Android.{apk,aab}` do stejného GitHub Release,
volitelně Firebase App Distribution) a `release-ios.yml` (TestFlight). Mobilní workflowy jsou
z repa Distribution (skill `release-flutter`).

Bundle id `com.ol1n.elftonRemote` na iOS i Androidu (Android dřív `now.olin.ol1nplay_remote`).
Složka v Distribution: `ElftonRemote` (`--app ElftonRemote`).

APK je od teď podepsané upload klíčem, ne debug klíčem, a má nové applicationId: kdo má starou
verzi z Releases, musí ji jednou odinstalovat a nainstalovat novou.

## Ruční kroky v účtech

1. **Apple Developer**: App ID `com.ol1n.elftonRemote` (bez App Group a extension), distribuční
   profil App Store → `Distribution/Apple/ElftonRemote/*.mobileprovision`.
2. **App Store Connect**: nová aplikace Elfton Remote, bundle `com.ol1n.elftonRemote`,
   SKU `ol1nelftonremote`; v TestFlightu interní skupina „Alfa“ s přístupem ke všem buildům.
3. **Google Play** (firemní účet, rovnou produkce): aplikace `com.ol1n.elftonRemote`.
4. **Firebase App Distribution** (volitelně): Android aplikace `com.ol1n.elftonRemote`,
   `google-services.json` → `Distribution/Android/ElftonRemote/`.
5. **Secrets**: `Distribution/scripts/setup-gh-secrets.sh --repo lioilsources/ol1nplay --app ElftonRemote`
   (vygeneruje i upload keystore do `Distribution/Android/ElftonRemote/`).

## Podpisový tým iOS

Team ID se do veřejného repa necommituje. Lokálně ho drží gitignorovaný
`app_remote/ios/Flutter/Team.xcconfig` (`DEVELOPMENT_TEAM = …`), který `Debug.xcconfig` a
`Release.xcconfig` načítají přes `#include?`. CI ho dostává ze secretu `IOS_TEAM_ID`.
