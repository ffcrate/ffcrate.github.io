# Field Notes entwickeln

Lade eine Textdatei herunter, stelle einen Entwurf nach dem Schließen wieder her und verlange eine Freigabe, bevor der Entwurf geöffnet wird.

## Lektionen

1. [Datei herunterladen und Inhalt prüfen](/de/guides/field-notes/network-request/index.md)

   Starte einen HTTP-Download per Schaltfläche und zeige die Datei an, sobald der Host ihren Hash geprüft hat.

2. [Entwurf speichern und wiederherstellen](/de/guides/field-notes/session-files/index.md)

   Speichere eine bearbeitete Notiz in einer Datei und lies sie nach dem Neuladen wieder ein.

3. [Arbeitsbereich sperren und entsperren](/de/guides/field-notes/local-access/index.md)

   Baue einen Sperrbildschirm, der den Entwurf erst nach erfolgreicher Freigabe wiederherstellt.

## Was du in den drei Etappen baust {#what-you-will-build}

Lass den Browser zuerst die zu dieser Anleitung gehörende Textdatei laden und zeige sie nach der Prüfung des Hashs an. Speichere dann eine Notiz als Datei und stelle sie nach dem Neuladen wieder her. Ergänze einen Sperrbildschirm, der den Entwurf erst nach erfolgreicher Freigabe öffnet.

## Beispiele ausführen {#what-to-bring}

Öffne die Lektionsvorschauen für die Szene aus `examples/field-notes`. Wenn du die Doku selbst bereitstellst, verwende HTTPS oder eine Loopback-Adresse, damit der Browser das private Dateisystem der Origin öffnen kann. [Dateisystem-Spezifikation](https://fs.spec.whatwg.org/)

## Festlegen, was beim Neuladen erhalten bleibt {#what-to-carry-into-your-app}

Die Vorschau speichert den Entwurf in einer Datei. Die Freigabe bleibt im Arbeitsspeicher, daher musst du nach dem Neuladen erneut entsperren. Der Bildschirm wird aktualisiert, sobald der Host das Ergebnis eines Befehls meldet.
