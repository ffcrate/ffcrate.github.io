# Übertragungsfunktion

Machen Sie einen Plan für den ursprünglichen Arbeitsbereich und montieren Sie einen Piloten aus unterstützten JSX-Komponenten.

## Bestandsregister

Führen Sie einen Befehl von der Wurzel des SDK aus. Er gibt JSON mit Paketen, Ökosystemen und Links zu den Migrationen der identifizierten Abhängigkeiten aus. Für das Monorepository übergeben Sie den Wurzelordner. Sie können das gewünschte Paket relativ auswählen.

```sh
tools/agent/ffcrate-agent migrate ../orders
tools/agent/ffcrate-agent migrate ../orders --package apps/mobile
```

## Pilotgeneration

Um JSX zu lesen, benötigen Sie TypeScript und Node.js. Das Dienstprogramm nimmt das installierte TypeScript vom Arbeitsbereich oder nimmt einen Pfad durch `--typescript` Das Team erstellt einen neuen Cargo-Arbeitsbereich außerhalb des ursprünglichen Ordners mit einer separaten Anwendung für jedes Paket mit den übertragenen Komponenten.

```sh
tools/agent/ffcrate-agent migrate ../orders --out ../orders-ffcrate
cd ../orders-ffcrate
cargo check --offline --workspace
```

## Was automatisch übertragen wird

Die einfachen exportierten Komponenten von React, React Native, Next.js und Expo werden übertragen. Die skalaren Requisiten aus dem destrukturierten Argument werden zu Rust-Strukturfeldern, der Pilot zeigt sie mit Testwerten. Text, Header, Container, einfache numerische Einbuchtungen und Größen, Buttons und kontrollierte Textfelder werden unterstützt. `useState` Es wird für Strings, logische Werte und Ganzzahlen übertragen, und die Aktionen müssen einen lokalen Zustand ändern, und die Taps und Eingaben behalten die entsprechenden Operationen bei, und der verfügbare Feldname wird zu seiner Signatur.

## Was ist mit dem Bericht zu tun

In `migration-report.json` Für die übertragene Komponente werden die Quell- und die generierten Dateien angegeben. `manual` Fahren Sie mit den entsprechenden Anleitungen für Routen, CSS, Servercode, Effekte und Benutzerkomponenten fort.
