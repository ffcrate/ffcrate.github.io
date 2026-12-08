# Szenenarchitektur

Verfolge einen Tastendruck durch die Szene und lege fest, wie lange der Bildschirm jeden Wert braucht.

## Folgen Sie einer Aktion {#action-flow}

Wenn du in Night Signal `Focus` wählst, sendet der Host ein `Action` an `Scene::update`. Der Handler liest Aktions-ID und Auswahl und schreibt die Stimmung ins Fenstermodell. `Scene::view` filtert den Katalog nach diesem Wert.

```text
input → host → Action → Scene::update → Model
                           ↓             ↓
                     WindowCommand   Scene::view → Node → renderer
```

Baue den Baum in `Scene::view` aus den aktuellen Eingaben. Gib Netzwerkanfragen und Fokusbefehle an den Host oder einen Dienst weiter. Gib asynchronen Antworten eine Anfrage- und Bildschirm-ID, damit du Antworten für geschlossene Bildschirme verwerfen kannst. [Unterrichtsstunden für Maßnahmen](/de/guides/start/actions/)

## Zustand nach Lebensdauer zuordnen {#state}

| Lebenszeit | Beispiel | Wo der Wert liegt |
| --- | --- | --- |
| Ein Renderdurchlauf | Anzahl passender Mixes | Aus Eingaben der Ansicht ableiten |
| Ein Besuch auf dem Bildschirm | Suchbegriff | Benannter Hook-Slot oder Zustand des Stapeleintrags |
| Solange das Fenster geöffnet ist | Gespeicherter Mix in Night Signal | Schlüssel im Fenstermodell mit der Mix-ID |
| Nach dem Schließen der App | Benutzereinstellungen | Datei, Datenbank oder Server |

Wenn du eine gefilterte Liste zwischenspeicherst, nimm Anfrage und Datenrevision in die Abhängigkeiten auf. Sonst kann bei neuen Einträgen das alte Ergebnis stehen bleiben. [Zustand und Wirkungen](/de/guides/hooks/)

## Schlüssel für Zeilen, Bildschirme und Portale wählen {#identity}

Verwende die Datensatz-ID als Zeilenschlüssel. Gib jedem Stapeleintrag einen eigenen Schlüssel, weil zwei Besuche desselben Datensatzes unterschiedliche Entwürfe haben können. Verschiebst du einen Knoten im selben Fenster in ein Portal, kannst du seinen Zustand mit `GlobalId` erhalten. Eine Aktions-ID leitet einen Klick oder eine Änderung zum Handler. Mehrere Zeilen können diese ID teilen und eigene Knotenschlüssel behalten. [Navigation](/de/libraries/routing/) · [Schichten und Portale](/de/libraries/layers/)

## Trennen Sie die Szene und den Host {#host}

Teste die Szene ohne Fenster, rendere sie im nativen Fenster oder projiziere sie ins Browser-DOM. Der Host liefert den Viewport und führt verfügbare Systembefehle aus. Gib beim Server-Rendering jeder Anfrage ihr eigenes Modell und verwende diesen Anfangssnapshot für die Hydration im Browser. Registriere Adapter über `Services`, damit dieselbe Szene mit einem Testdienst oder einer Host-Implementierung läuft. [Projektstruktur](/de/guides/project-structure/) · [Web-Host](/de/guides/web/)
