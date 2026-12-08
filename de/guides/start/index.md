# Night Signal entwickeln

Baue eine Musik-App mit durchsuchbarem Katalog, gespeicherten Mixes und einem Player, der beim Bildschirmwechsel weiterspielt.

## Lektionen

1. [Erstes Fenster starten](/de/guides/start/first-window/index.md)

   Öffne Night Signal und sieh dir an, wie eine Rust-Szene den Inhalt eines nativen Fensters liefert.

2. [Karte aus einem Mix erstellen](/de/guides/start/components/index.md)

   Verwende denselben Katalogeintrag für Titel, Cover und Schlüssel einer Karte. Passe die Cover an breite und schmale Fenster an.

3. [Mixes nach Stimmung filtern](/de/guides/start/actions/index.md)

   Sende die ausgewählte Stimmung von einer eigenen Schaltfläche an die Szene und zeige die passenden Mixes an.

4. [Suche zum Katalog hinzufügen](/de/guides/start/search/index.md)

   Speichere die Suchanfrage im Zustand des Bildschirms und filtere nach Suchanfrage und Stimmung.

5. [Einen Mix öffnen und zur Suche zurückkehren](/de/guides/start/navigation/index.md)

   Verwende einen Navigationsstapel für den Zustand der Bildschirme und speichere Mixes anhand ihrer IDs.

6. [Player beim Bildschirmwechsel weiterlaufen lassen](/de/guides/start/playback/index.md)

   Steuere den Audioplayer über den Host und zeige seine Abspielposition an. Der Player bleibt eingebunden, während die Bildschirme darüber wechseln.

## Fertige App ausprobieren {#result}

Wähle `Listen now`, um Relay at Dusk abzuspielen. Wähle während der Wiedergabe `Unwind`, öffne Glass Tide und wähle `Save`. Unter `Saved` steht jetzt Glass Tide. Relay at Dusk läuft weiter. Ziehe den Mini-Player in der Smartphone-Vorschau nach oben, um Zeitleiste und Wiedergabesteuerung zu öffnen.

## So arbeitest du mit dem Kurs {#how-to-follow}

Beginne mit der ersten Lektion. Jeden Zwischenstand kannst du separat aus demselben Beispiel in `examples/night-signal` starten. Die Oberfläche schreibst du mit `ffcrate::view!`, den Zustand, die Aktionen und Anfragen an den Host in Rust. Die drei Audioclips und ihre Cover sind enthalten.

Du kannst jeden Zwischenstand im Browser ausprobieren. Für den lokalen Start brauchst du Rust und die Build-Werkzeuge für macOS oder Windows. [Rust installieren](https://www.rust-lang.org/tools/install)

## Nach der letzten Lektion {#next}

Führe die Tests für Tastaturbedienung und Barrierefreiheit aus, baue die Desktop-App und exportiere eine Seite, die du über HTTP bereitstellen kannst. [Night Signal testen und veröffentlichen](/de/guides/ship/)

In Field Notes lädst du eine Datei herunter, stellst nach dem Schließen einen Entwurf wieder her und behandelst eine verweigerte Berechtigung. [Field Notes entwickeln](/de/guides/field-notes/)
