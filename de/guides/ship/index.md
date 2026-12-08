# Night Signal testen und veröffentlichen

Führe die UI-Tests aus, baue die Desktop-App und exportiere den ersten Bildschirm als HTML.

## Lektionen

1. [Suche, Navigation und Wiedergabe testen](/de/guides/ship/verify/index.md)

   Führe die Szene mit Testkit aus und prüfe anschließend Ton und Tastatureingabe in der laufenden App.

2. [Desktop-Release bauen](/de/guides/ship/desktop-release/index.md)

   Baue Night Signal mit Covern und Audio und prüfe die Abhängigkeiten für dein Release-Ziel.

3. [Ersten Bildschirm als HTML exportieren](/de/guides/ship/web-host/index.md)

   Rendere dieselbe Rust-Szene als HTML und vergleiche die Datei mit einer interaktiven Sitzung im Browser.

4. [Smartphone-Layout und native Eingabe prüfen](/de/guides/ship/mobile-host/index.md)

   Probiere den kompakten Player im Browser aus und prüfe Systemtastatur und Navigation im nativen Storybook.

## Mit dem fertigen Beispiel beginnen {#starting-point}

Verwende den Zwischenstand `playback` aus dem Repository. Er enthält die fertige App. Du kannst direkt hier anfangen. [Night Signal entwickeln](/de/guides/start/)

## Was du in jeder Lektion prüfst {#host}

Beginne mit den Verhaltenstests. In der Desktop-Lektion baust du die App mit Audio und Covern. Die Web-Lektion exportiert die Startansicht als HTML. Für Mobilgeräte vergleichst du die Smartphone-Vorschau mit der Systemeingabe im nativen Storybook.

## Auf dem Zielsystem testen {#boundary}

Die Tests ohne Fenster prüfen Suche und Zurücknavigation. Prüfe für den Release die Abhängigkeiten mit genau deinem Ziel und deinen Features. Teste danach Wiedergabe und Tastaturfokus in der installierten App.
