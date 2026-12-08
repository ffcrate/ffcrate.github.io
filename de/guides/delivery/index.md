# Releases und OTA

Wähle und signiere das Desktop-Paket und teste ein Update von der vorherigen Version.

## Build-Konfiguration festhalten {#release-inputs}

Halte Cargo-Paket, Programm, Ziel, Version und aktivierte Features fest. Prüfe für diese Konfiguration die normalen und die Build-Abhängigkeiten. Signiere das Paket nach dem lokalen Test mit der Plattform-Identität für die Auslieferung. [Lektion zum Desktop-Release](/de/guides/ship/desktop-release/) · [Notarisierung bei Apple](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)

## Wählen Sie einen Installateur {#formats}

| Format | Inhalt | Erste Kontrolle |
| --- | --- | --- |
| Portable | App mit ihren Ressourcen | Aus einem neuen Verzeichnis starten |
| Online | Installer lädt das signierte Paket | Installation bei nicht erreichbarem Spiegel |
| Offline | Installer enthält das signierte Paket | Ohne Verbindung installieren |

Rufe die Hilfe des Packwerkzeugs auf, um die Optionen deiner Arbeitskopie zu sehen.

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

## Update von der vorherigen Version testen {#ota}

Lege das signierte Paket und den passenden Release-Index auf jede HTTPS-Quelle. Ein statischer HTTPS-Host genügt. Teste mit unterschiedlichen Versionen auf den Spiegeln, ob der Updater das neueste passende Paket wählt und eine ungültige Signatur ablehnt. Beginne mit der installierten Vorgängerversion und prüfe, ob die Einstellungen beim Update und bei einem Installationsfehler erhalten bleiben. [OTA-Konfiguration](/de/libraries/ota/) · [Verpackungen](/de/libraries/pack/)

## Überprüfen Sie das ausgewählte OS {#platform}

Teste das installierte Paket auf jedem unterstützten Desktop-System. Verwende mobil den gewählten Vertriebskanal und prüfe dessen Anforderungen. Teste im Web auf der Ziel-Origin und prüfe, ob der Service Worker die zwischengespeicherten Assets aktualisiert. [Webexporte](/de/guides/web/#offline) · [Mobiler Host](/de/guides/ship/mobile-host/)
