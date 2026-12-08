# Projektstruktur

Beginne mit einem Rust-Paket. Trenne gemeinsame Ansichten, Fachregeln und Host-Einstiegspunkte in Pakete, wenn sie unabhängig gebraucht werden.

## Wann ein eigenes Paket sinnvoll ist {#where-to-put-repository-boundaries}

Bei einer ausführbaren Datei liegt der Einstieg in `src/main.rs` und jeder Bildschirm in einem Modul wie `src/orders/`. Lege Ressourcen in `assets/` und Integrationstests in `tests/` ab.

Gib einem weiteren Host oder Tool mit eigenem Einstieg ein Paket im selben Cargo-Workspace. Die Mitglieder teilen sich `Cargo.lock`. Setze gemeinsame Versionen und Pfade in `[workspace.dependencies]` und aktiviere die nötigen Features je Host. [Cargo-Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)

Halte Storybook, Beispiele und Werkzeuge bei der API, die sie nutzen. Wenn App und SDK unabhängig erscheinen, lege die SDK-Version in der App fest. Beim Entwickeln gegen eine lokale Kopie verwende eine Cargo-Abhängigkeit mit `path`.

## Develop in parallel Git worktrees {#worktrees}

Give each worktree its own Cargo target and build directories. Cargo already shares downloaded registry and Git sources through `CARGO_HOME`. The `target` directory holds compiled objects and libraries for your workspace and its dependencies, incremental state, tests, executables and debugging symbols. On macOS, the default `unpacked` debugging format also keeps object files for the debugger. Features, platforms and profiles can produce additional copies. Sharing the compiler output directory can make a build in one worktree reuse stale code from another. [Cargo build cache](https://doc.rust-lang.org/cargo/reference/build-cache.html) · [Cargo debug information](https://doc.rust-lang.org/cargo/reference/profiles.html#split-debuginfo) · [Cargo worktree freshness issue](https://github.com/rust-lang/cargo/issues/12516)

For `ffcrate = { path = "../ffcrate" }`, resolve that sibling in each worktree. From an application checkout with a sibling SDK, run the following in a POSIX shell.

```sh
sdk=$(cd ../ffcrate && pwd -P)
mkdir -p ../feature-a
git worktree add -b feature-a ../feature-a/app
ln -s "$sdk" ../feature-a/ffcrate
cd ../feature-a/app
```

Keep the shared SDK checkout at a fixed revision during app-only work. When a branch changes the SDK, give that branch its own SDK checkout at the sibling path.

Verwendung `cargo check` in worktrees where you only need compiler feedback. It writes metadata and builds tools needed at compile time. Build, run and link tests in the worktrees that need executables.

```sh
CARGO_PROFILE_DEV_INCREMENTAL=false cargo check --locked --offline
```

For a worktree that runs an app and needs to save disk space, set these options before the first build and keep them in the launch environment for Fast Refresh.

```sh
export CARGO_PROFILE_DEV_DEBUG=0
export CARGO_PROFILE_DEV_INCREMENTAL=false
cargo build --locked --offline
```

Verwendung `CARGO_PROFILE_DEV_DEBUG=line-tables-only` to keep file and line information for backtraces. On macOS, `CARGO_PROFILE_DEV_SPLIT_DEBUGINFO=packed` puts that information in `.dSYM` bundles and can reduce disk use further. Leave incremental compilation enabled in worktrees where faster repeated builds matter more than disk use. Changing these settings creates a new set of build artifacts. [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)

Desktop Storybook uses the same Cargo target directory for its host and its local Fast Refresh worker. The default is `target` in its worktree. When you move that directory, pass `CARGO_TARGET_DIR` in the launch environment. Other desktop apps using `Reloadable::new` can opt in with `Watch::target_dir`. When migrating from an older Desktop Storybook, the previous `target/ffcrate-live/build` can be removed after stopping any older instances that use it.

Start with plain Cargo. If the second worktree still spends a lot of time rebuilding dependencies, measure a compiler cache with the same commit, compiler, profile, target and features in two fresh worktrees. On APFS, Kache and mbx can restore matching files as copy-on-write clones when the cache and targets share a volume. Absolute paths and compiler settings can change artifact bytes even when source code matches. [Kache configuration](https://ninja.kunobi.com/docs/kache/getting-started/configuration) · [sccache](https://github.com/mozilla/sccache#usage) · [mbx output restoration](https://mr-boxington.jdx.dev/installation#supported-platforms)

Let each running Storybook use the source checkout that built it. Give web servers different ports and choose a different simulator or emulator for each native mobile worktree. [Web Storybook development server](/de/guides/web/#live-reload)

## Desktop, Mobile und Webhosts

Das Beispiel hat drei Einstiegspunkte und eine gemeinsame UI-Bibliothek. Auch die erzeugte App und das Storybook verwenden dieselbe Bibliothek und laufen als getrennte Programme.

```text
orders-app/
  Cargo.toml
  Cargo.lock
  README.md
  apps/
    desktop/             # Windows, menus and packaging
    mobile/              # iOS and Android entry points, manifests and permissions
    web/                 # HTTP entry point, SSR, Wasm loading and PWA
  crates/
    orders-ui/
      src/
        lib.rs
        app.rs           # Shared shell and scene composition
        routes.rs        # Route table
        screens/
          orders.rs      # Screen composition and actions
        features/
          order_filter/  # Shared by screens that use the same filter
        shared/
          theme.rs       # Product roles and styling
    orders-domain/       # Order types, validation and rules
    orders-data/         # Data adapters, requests and persistence
  assets/
  docs/
  scripts/
  tests/
```

Deklariere `OrderSource` in `orders-domain` und gib beim Start die Implementierung vor. So liest die UI auf jedem Host Bestellungen über denselben Vertrag. Lege iOS-Manifest, Windows Share Target und Service-Worker-Einstellungen beim jeweiligen Host ab.

```text
desktop / mobile / web ──→ orders-ui   ──┐
                      └──→ orders-data ──┴──→ orders-domain
```

## Wohin eine Änderung gehört {#where-new-code-belongs}

| Änderung | Standort |
| --- | --- |
| Layout und Events für einen Bildschirm | Modul in `screens/` |
| Validierungs- oder Geschäftsregeln | Fachtypen und normale Rust-Tests |
| Ablauf für mehrere Bildschirme | Modul in `features/` mit kleiner öffentlicher API |
| HTTP, SQL, Dateien und Cache | Adapter von Transportdatensätzen zu Fachtypen |
| Widget oder Theme-Rolle für mehrere Bildschirme | `shared/ui` oder `shared/theme` |
| OS-Einstellungen und Service-Initialisierung | Paket für diesen Host |

Halte die Dateien eines Ablaufs zusammen. Reexportiere die für Aufrufer nötigen Typen mit `pub use`. Brauchen zwei Module denselben Typ, lege ihn zur beschriebenen Regel oder zu den Daten. [Feature-Sliced Design](https://feature-sliced.design/docs/reference/slices-segments) · [Sichtbarkeit Rust](https://doc.rust-lang.org/reference/visibility-and-privacy.html)

## Zustand und Ereignisse

Baue den `Node`-Baum aus dem Modell in `Scene::view`. Ändere in `Scene::update` das Modell oder sende ein `WindowCommand`. Führe langsame I/O über einen Dienst oder Host-Task aus und übertrage eigene Werte zwischen Threads.

Write screens with `ffcrate::view!`. Use the short hook forms in `#[component]` for local state, effects and events. Mount a root function with `ComponentScene`. Inside an existing scene, pair `Scope::render` with `Scope::dispatch`. [Zustand und Wirkungen](/de/guides/hooks/)

Halte den Feldentwurf am Bildschirm. Lege einen Filter in die URL, wenn ein geteilter Link ihn wiederherstellen soll. Schreibe Einstellungen und Entwürfe in den Speicher, wenn sie einen Neustart überdauern müssen.

Verwende Datensatz-IDs für Zeilenschlüssel und eigene Schlüssel für Navigationseinträge. Beende Abonnements, wenn die zugehörige Komponente entfernt wird. Trenne Fenstermodelle und anfragespezifische `Services`-Bereiche. [Szenenarchitektur](/de/guides/architecture/) · [Navigation und Deep Links](/de/libraries/routing/)

## Projektdokumentation

Show JSX first when teaching UI. Use the short hook forms in the first example, and show a named call when the example requires an explicit key. Put Rust models, host setup and build commands next to the step that uses them.

Schreibe Start- und Testbefehle, SDK-Version und Einstiegspunkte in `README.md`. Halte Architekturentscheidungen in `docs/` fest.

Beschreibe ein Ergebnis, das sich reproduzieren lässt. Prüfe für `/orders/`, ob Zurück aus der Detailansicht den Filter erhält und eine neue Liste mit leerem Filter startet.

- Markdown, Rust-API und Storybook-Beispiele für die gewählte SDK-Version findest du in `llms.txt` und im Versionskatalog.
- Prüfe die gemeinsame Szene mit `ffcrate-testkit`. Teste Systemtastatur, Berechtigungsabfragen und Signatur auf dem Zielhost.
- Prüfe den `normal,build`-Abhängigkeitsgraphen für das Release-Ziel und seine Features. Tracing-Werkzeuge und Testdaten bleiben im Entwicklungsbuild.

[Entwickeln Sie mit dem lokalen Agenten](/de/agents/) · [Migration aus React](/de/guides/migrate-react/)
