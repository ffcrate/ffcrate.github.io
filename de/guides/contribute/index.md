# Entwickeln und Verifizieren einer Änderung

Zeige das geänderte Verhalten im Storybook, teste die Szene und starte den betroffenen Host.

## Im Storybook nachstellen {#story}

Verwende in der Story dieselbe Komponente und dieselben Callbacks wie in der App. Für leere Listen und fehlgeschlagene Anfragen nutze lokale Testdaten. Braucht das Verhalten eine Plattform-API, zeige es in der nativen Story und prüfe das gemeinsame Layout im Browser. [Storybook](/de/libraries/storybook/)

## Passenden Regressionstest wählen {#tests}

Teste Regeln ohne UI mit einem Rust-Test. Hänge mit Testkit die Szene in einen Viewport bekannter Größe ein und sende die relevanten Aktionen. Prüfe Systemtastatur, Dialoge und Berechtigungsabfragen auf der Zielplattform.

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

Der Night-Signal-Test prüft, ob Zurück die Suche erhält und ob ein verspäteter Wiedergabestatus den neuen Track ausgewählt lässt. [UI-Prüfstunde](/de/guides/ship/verify/)

## Inspizieren Sie Entwicklungs-Builds {#debug}

Öffne DevTools für den eingebundenen Knoten, seine Hook-Slots und die letzten Aktionen. Auf Hosts mit Fast Refresh lädt eine kompatible Szene im laufenden Prozess neu. Wenn dabei Zustand verloren geht, prüfe die Szenen-ABI und die Knoten- und Slot-Schlüssel. [DevTools](/de/libraries/devtools/) · [Fast Refresh](/de/libraries/fast-refresh/)

## Rebuild Docs und Release-Ziele {#docs}

Aktualisiere Beispiel und API zusammen. Die Kursausschnitte stammen aus den verlinkten Rust-Dateien. Baue die Website neu und teste Vorschau, Links und Kopierfunktion. Kompiliere vor dem Release mit den vorgesehenen Features und starte die fertige ausführbare Datei. [Rust API](/de/api/) · [Freigabeleitfaden](/de/guides/delivery/)
