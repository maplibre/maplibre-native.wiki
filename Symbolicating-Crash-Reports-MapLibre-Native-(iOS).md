> [!NOTE]
> For information on symbolicating Android crash reports, see [this page](https://github.com/maplibre/maplibre-native/wiki/Symbolicating-Crash-Reports-MapLibre-Native-(Android)).

---

You may use tools like [Xcode organizer](https://developer.apple.com/news/?id=nra79npr) or [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics) to gather crash reports from the field. These crashes may not be easily reproducible and happen only for a small number of users. Since stability has a very high priority, we still appreciate receiving crash reports of this kind.

We include debug symbols with every [iOS release](https://github.com/maplibre/maplibre-native/releases?q=ios-&expanded=true).

<img width="400" alt="Screenshot 2024-05-30 at 13 42 40" src="https://github.com/maplibre/maplibre-native/assets/649392/967b6e5a-da1b-4aae-96b3-19f1e63ca61e">

Please refer to this guide to symbolicate your crash report:

- [Adding identifiable symbol names to a crash report](https://developer.apple.com/documentation/xcode/adding-identifiable-symbol-names-to-a-crash-report)

