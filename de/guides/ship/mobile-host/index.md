# Smartphone-Layout und native Eingabe prüfen

Probiere den kompakten Player im Browser aus und prüfe Systemtastatur und Navigation im nativen Storybook.

[Überprüfung und Schiffsübersicht](/de/guides/ship/index.md)

## Überprüfen Sie das kompakte Layout {#preview}

Wechsle im fertigen Beispiel zwischen den Profilen für iOS und Android. Spiele einen Mix ab, scrolle im Katalog und öffne Glass Tide. Das Cover steht über dem Text, die Karten stehen in Zeilen und der Player bleibt unter dem Scrollbereich. [Night Signal Vorschau](/de/guides/start/playback/#preview)

## Starten Sie den nativen Storybook {#native}

Installiere auf macOS Xcode und das Rust-Ziel für die Architektur deines Simulators. Starte den Simulator und prüfe mit `xcrun simctl list devices booted`, ob er läuft. [Im Simulator ausführen](https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device)

```sh
ios_app=$(./scripts/build-mobile-storybook.sh ios)
xcrun simctl install booted "$ios_app"
xcrun simctl launch --terminate-running-process booted local.factory.ffcrate.storybook
```

Installiere für Android ein JDK, die SDK-Plattform und Build-Tools sowie NDK 27.1.12297006. Setze `ANDROID_SDK_ROOT`. Liegt das NDK in einem eigenen Verzeichnis, setze auch `ANDROID_NDK_HOME`. Ermittle die Emulator-ID mit `adb devices` und ersetze unten `ANDROID_SERIAL`. Setze bei einem Intel-Emulator vor dem Build `FFCRATE_ANDROID_ABI=x86_64`. [Android Debug Bridge](https://developer.android.com/tools/adb)

```sh
android_apk=$(./scripts/build-mobile-storybook.sh android)
adb -s ANDROID_SERIAL install -r "$android_apk"
adb -s ANDROID_SERIAL shell am start -W -n local.factory.ffcrate.storybook/dev.ffcrate.MobileActivity
```

Night Signal hat einen Desktop-Einstiegspunkt. Öffne für mobile Tests `Navigation` im nativen Storybook, um System-Zurück zu prüfen, oder `Chat composer` für Fokus und Bildschirmtastatur. [Mobile Host Guide](/de/guides/web/#mobile)

## Überprüfen Sie eine Systeminteraktion {#check}

Fokussiere in `Chat composer` das untere Feld und drehe das Gerät bei geöffneter Tastatur. Prüfe, ob du deine Eingabe weiter siehst. Drücke unter Android Zurück und beobachte, wie die Tastatur schließt. Wenn du Night Signal selbst portierst, prüfe zusätzlich Safe Areas, Audio-Unterbrechungen und den Screenreader des Systems.
