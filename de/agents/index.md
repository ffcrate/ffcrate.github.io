# FFCrate 0.9.0

## Entwickeln Sie mit dem lokalen FFCrate-Agenten

Die CLI verwendet Python 3.9 oder höher und die Standardbibliothek. Die native App-Bridge ist in Debug-Builds mit der Cargo-Funktion `agent` verfügbar. Der MCP-Server verwendet stdio. Die App-Bridge hört auf Loopback und akzeptiert das Sitzungstoken, das beim Starten der Anwendung erstellt wird. Ein Release-Build hat keine Agent-Bridge.

### Starten Sie ein Projekt mit Storybook

```sh
python3 tools/agent/ffcrate-agent new inventory-app
cd inventory-app
cargo run --locked --offline
cargo run --locked --offline --bin storybook
cargo test --locked --offline
```

The generated project builds the app and Storybook as separate executables. Both share the same JSX screens and Rust state. Follow the generated counter for the short hook forms in `#[component]`. Nest children in `view!` and keep fixed styles in literal classes. Pass `--no-storybook` when the app owner has chosen to skip Storybook. An existing project can remove `storybook` von seinen Standard-Cargo-Funktionen, um den Standard-Storybook-Build zu deaktivieren.

### Starten Sie ein Debug-Ziel

```sh
cargo build --locked --offline -p ffcrate-gallery --features agent
python3 tools/agent/ffcrate-agent launch macos

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh ios
python3 tools/agent/ffcrate-agent launch ios --device DEVICE --artifact 'target/mobile/ios/debug/FFCrate Storybook.app'

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh android
python3 tools/agent/ffcrate-agent launch android --device emulator-5554 --artifact target/mobile/android/debug/ffcrate-storybook.apk
```

Verwendung `launch windows` für eine ausführbare Datei, die auf Windows In Ihrer eigenen nativen App rufen Sie `Application::agent_from_launcher()` hinten `#[cfg(all(debug_assertions, feature = "agent"))]` und legen Sie Ihre App `agent` Merkmal zu `ffcrate/agent`. Mobiler Start akzeptiert `--app-id` und eine voll qualifiziert Android `--activity`. Android Der Start benötigt eine debuggbare APK. `adb run-as` Kann das token an die app übergeben.

Für das Web verwenden Sie `FFCRATE_WEB_PROFILE=web-dev FFCRATE_WEB_AGENT=1 sh scripts/build-web-storybook.sh` . Öffnen Sie den lokal bedienten Storybook in einem separaten Chrom-Profil mit einem Loopback-DevTools-Port und führen Sie dann `launch web --device PORT --artifact URL` aus. Der Adapter verwendet Node.js 22 oder höher. Native Targets verwenden den FFCrate-Semantikbaum und die Host-Eingabe-Pipeline. Der Webadapter verwendet Chromiums DOM und das Eingangsprotokoll.

### Connect und Inspect

```sh
python3 tools/agent/ffcrate-agent --session SESSION config codex
python3 tools/agent/ffcrate-agent --session SESSION inspect --details
python3 tools/agent/ffcrate-agent --session SESSION test chat-composer
```

Verwenden Sie `config claude` , `config cursor` oder `config vscode` für JSON-Konfiguration. `tools` druckt die Eingabeschemata für CLI und MCP. `sessions` listet gespeicherte Sitzungen auf. Der Server verhandelt MCP 2026-07-28 und die unterstützten Legacy-Handshake-Revisionen.

Verwenden Sie semantische Selektoren `role`, `name` oder eine undurchsichtige Schnur `id`Native Frames verwenden logische Fensterkoordinaten. Die Webinspektion enthält Elemente unterhalb des Viewports mit `presented: false`Inspection gibt Steuerelemente, Fokus, gemessenes Tastatur-Inset, Komponentenidentitäten, getippte Hook-Vorschau, Renderänderungen, Thread-Rückrufraten und Quellorte zurück. `ffcrate_edit_hook` wendet eine typisierte Bearbeitung durch die DevTools Hakencodec. `ffcrate_reload` Der Web-Befehl lädt das Dokument neu.

Der native Inspektor und der Web-Inspektor können den Kontext einer ausgewählten Komponente kopieren, einschließlich der Quelle, der Hook-Werte, der aktuellen Route und der letzten Commits. Für die Automatisierung verwenden Sie `ffcrate_element_context` . `ffcrate_preview` öffnet eine Geschichte aus dem installierten Katalog und gibt ein Bild und den gerenderten Baum zurück, nachdem die Überschrift der Geschichte erscheint.

Wählen Sie **Inspektion** in der Debug-Web-Canvas-Symbolleiste oder **Dev-Menü: Open DevTools** in der Anwendung. Wählen Sie eine mit Tasten versehene Ansicht oder Komponente aus, um einen Hintergrund, eine Textfarbe, einen Radius, ein Padding, eine Lücke, eine Schriftgröße oder eine Opazität zu versuchen. Wenden Sie im Abschnitt Aussehen an und verwenden Sie das Erscheinungsbild zurücksetzen, um die Werte aus der Szene wiederherzustellen. Der Override gehört zum aktuellen Debug-Fenster und der Route, und der Inspektor wendet es an, bevor der Renderer den Baum misst.

### Wiederholbare Beweise einfangen

`ffcrate_test` liest ein Szenario aus dem Arbeitsbereich. Das Beispiel des Chat-Komponisten öffnet die Story, prüft Fokus und Frames um die reale Software-Tastatur, tippt mehrere Zeilen ein, sendet den Entwurf und erfasst Screenshots und eine Chrome Trace-Datei. Der Bericht zeichnet Fehler und Artefakte pro Schritt unter `target/ffcrate-agent/artifacts/` auf. `counter` ist ein kürzeres Szenario für native oder Web. Das ursprüngliche Chat-Komponisten-Szenario setzt einen neuen Prozess voraus. Das Wiederholen gegen eine Sitzung mit einer vorhandenen identischen Nachricht kann einen mehrdeutigen Selektor erzeugen.

`ffcrate_evaluate` für mehrere Szenarioberichte verwenden, um Fehler und den Median der verstrichenen Zeiten nach Plattform und Story zu gruppieren. `baseline`-Berichte übergeben, um Läufe mit verschiedenen Agentenanweisungen oder Tools zu vergleichen. Szenario, Ziel und Startzustand über Läufe hinweg gleich halten. `ffcrate_trace_summary` für Phasenebenenmedian, p95 und maximale Dauer, Rückruf-Kadenz, Speicher und Ansichtszähler verwenden. Berichte bewahren teilweise Beweise, wenn ein Szenario ausfällt.

Verwenden Sie `ffcrate_accessibility`, um fehlende zugängliche Namen, doppelte semantische Identifikatoren und ungültigen Fokus zu finden. Kleine Trefferbereiche werden für die manuelle Überprüfung markiert. Überprüfen Sie die Reihenfolge der Bildschirmlesevorgänge und die Interaktion auf dem Zielbetriebssystem, wenn Sie eine Änderung akzeptieren.

### Autor, Bau und Diagnose

- `ffcrate_catalog` durchsucht Geschichten, API-Komponenten, Bibliotheken und Leitfäden. `ffcrate_docs` liest Markdown und `ffcrate_tokens` zeigt die Themenwerte, die SDK verwendet. Führen Sie `scripts/build-docs.sh` aus und behalten Sie das generierte `agents/<version>/`-Verzeichnis für jedes veröffentlichte SDK . Verwenden Sie `--project PATH`, um den SDK oder `--version VERSION --docs PATH` der Anwendung zu erkennen, um einen archivierten Katalog anzuheften.
- `ffcrate_scaffold` druckt einen JSX-Bildschirm, eine Geschichte oder ein Formular. `ffcrate_map_design` liest lokale Figma-Dokumente und variable Daten sowie explizite Zuordnungen. Es gibt eine JSX-Ansicht und IDs zurück, die eine manuelle Zuordnung erfordern.
- `ffcrate_check` gibt Compiler-Diagnose und ein lokales Protokoll zurück. `ffcrate_migrations` extrahiert Abwertungen aus dem tatsächlichen SDK. `ffcrate_release_dependencies` überprüft den gesperrten Normal- und Build-Graphen.
- `ffcrate_build_artifact` meldet Größe und SHA-256 für ein Build- oder signiertes Update-Artefakt. `ffcrate_verify` kombiniert Pakettests, Abhängigkeitsprüfungen, Artefakt-Hashes und Szenario-Beweise. Sowohl CLI als auch MCP melden Fehler in maschinenlesbarer Form.
- `ffcrate_crash_report` akzeptiert Apple `.ips`-Berichte, Android native Grabsteine und Play Vitals `reportText`, Sentry Event JSON und FFCrate's lokalen Frame-Export. Symbolication verwendet die Build-ID und eine verifizierte lokale Symboldatei. Java/Swift-Operationen ohne native Frame-Adressen und Anbieter-Backend-APIs bleiben außerhalb dieses Befehls.
- `ffcrate_skills` entdeckt Workspace-Rezepte oder liest die explizit deklarierten `[package.metadata.ffcrate]` `skills`-Einträge eines Pakets.

### Hook keys in generated code

Use the short forms in examples for readers. When editing app code, preserve any existing explicit key. Use the named `cx` methods in helpers without `#[component]` and where a key is part of the component's contract. Derive keys for repeated calls in one scope from stable item IDs.

| API | When to use an explicit name |
| --- | --- |
| `use_state` | Preserve a state slot when renaming a binding. The window, component instance, key and value schema determine which saved value is read. |
| `use_memo`, `use_ref`, `use_imperative_ref` | Give repeated calls in one scope distinct cache or reference slots. |
| `use_element_ref` | Keep a target key stable when callers address the same element, or assign a distinct key to each target in a loop. |
| `use_effect`, `use_imperative_handle` | Give each effect or handle publication in a reusable helper its own lifecycle slot. Setup and cleanup match by that slot. The short statements have separate slots per call site. |
| `use_sync_external_store` | Choose one slot per subscription when a helper runs several times in one scope. Pass store identity separately to control when to resubscribe. |
| `on`, `on_press` | Preserve an existing action ID or use the same key intentionally for a control's different event kinds. Render and dispatch must calculate the same ID. |
| `use_worklet` | Preserve a lane ID or choose a recognizable thread name for diagnostics. Keep the host program ID as a separate argument. |
| `use_debug_value` | Give diagnostics distinct inspector labels. The label is display text. |

`use_derived`, `use_context`, `use_service`, `use_safe_area`, `use_dimensions`, `use_orientation` und `use_viewport` have no slot-name parameter. `on_worklet` takes the existing worklet handle. See short and named examples in the [hook reference](/de/libraries/hooks/#api).

### Lokale Design- und Release-Inputs

Geben Sie den Figma-Komponentenschlüssel oder die Instanz-ID als Schlüssel in `components` weiter. Ein abgebildetes Steuerelement benötigt eine Aktions-ID. Verwenden Sie `tokens`, um eine Variablen-ID, einen Variablennamen oder einen Variablenschlüssel einer FFCrate-Rolle zuzuordnen. Die CLI meldet Einschränkungen, die nicht abgeleitet werden können. Eine minimale Zuordnung sieht so aus.

```json
{
  "components": {"figma-send-button-key": {"type": "Button", "action": 101, "label": "Send"}},
  "tokens": {"VariableID:31:5": "accent"}
}
```

Archiv-Symbol-Dateien neben der Veröffentlichung und Aufzeichnung der per-Datei SHA-256 mit `ffcrate_build_artifact`. Das Archiv JSON hat `schema: 1` und ein `builds`-Objekt, das durch Crash-Report-Build-ID eingegeben wird. Jeder Eintrag liefert `path`, `sha256` und `format` (`macho`, `elf`, `pe` ). Mach-O-Einträge können auch `arch` setzen. Punkt `path` in der DWARF-Datei des dSYM, ein unstripped ELF oder das PE-Bild mit seinen entsprechenden Debug-Daten. Mach-O verwendet `xcrun atos`. ELF und PE verwenden ein installiertes `llvm-symbolizer`. Zeilen ohne übereinstimmenden Build bleiben ungelöst.

```sh
python3 tools/agent/ffcrate-agent call ffcrate_verify --args '{"package":"ffcrate","replays":["target/ffcrate-agent/artifacts/SESSION/runs/RUN/report.json"],"artifacts":["target/release/app"],"output":"ci"}'
```

### Referenzen

Next.js stellt die versionenangepasste Dokumentationsreferenz und Storybook den Komponentenkatalog und die Interaktionsreferenz bereit. [Next.js AI-Tools](https://nextjs.org/docs/app/guides/ai-agents), [Storybook MCP](https://storybook.js.org/docs/ai/reference/mcp-server) .

Slint und Flutter zeigen, wie man ein schnelles Test-Backend von UI-Integrationstests trennt. Das FFCrate-Szenario übt die laufende App mit ihrer Systemtastatur aus. [Slint Testing Backend](https://github.com/slint-ui/slint/blob/master/internal/backends/testing/README.md), [Flutter WidgetTester](https://api.flutter.dev/flutter/flutter_test/WidgetTester-class.html), [Dart MCP](https://dart.googlesource.com/ai/+/HEAD/pkgs/dart_mcp_server/README.md) .

Die Eingabe- und Crashadapter folgen den veröffentlichten Datenverträgen [Figma-Knotentypen](https://developers.figma.com/docs/rest-api/file-node-types/), [Apple-Symbolisierung](https://developer.apple.com/documentation/xcode/adding-identifiable-symbol-names-to-a-crash-report), [Sentry Debug Dateien](https://docs.sentry.io/platforms/native/data-management/debug-files/) .

Such- und Toolaufrufe verwenden die versionierten MCP-Verträge. [MCP-Entdeckung](https://modelcontextprotocol.io/specification/2026-07-28/server/discover), [MCP Versionierung](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) .
