# Web und statischer Export

Rendere HTML auf dem Server oder beim Build. Binde eine Browsersitzung ein, wenn die Seite auf Eingaben reagieren soll.

## HTML, DOM oder Canvas wählen {#rendering}

| Ziel | API oder Host | Was du im Browser bekommst |
| --- | --- | --- |
| Server-HTML oder statischer Export | `Dom::new` und `Dom::html` | HTML mit fertig gerenderter erster Ansicht |
| Interaktive Web-App | `Session`, Wasm und Browseradapter | DOM-Updates, Eingabe und Browsernavigation |
| Vorrichtung und Komponentenvorschau | `ffcrate-preview` und sein Canvas-Adapter | Interaktive Szene mit gewähltem Viewport und Safe Area |

Der Export von Night Signal schreibt die erste Ansicht und Cover auf die Festplatte. Das Web Storybook verbindet auch eine Wasm-Sitzung und kann im SPA-Modus mit einem leeren Wurzelelement starten. [Ersten Bildschirm als HTML exportieren](/de/guides/ship/web-host/)

## Führen Sie das Web Storybook aus {#storybook}

Führe die Befehle in einer POSIX-Shell im SDK-Repository aus. Sie erstellen und starten den Standard-Release-Export. [WebAssembly-Ziel für Rust](https://doc.rust-lang.org/rustc/platform-support/wasm32-unknown-unknown.html)

```sh
rustup target add wasm32-unknown-unknown
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

Öffne die Navigation-Story, tippe einen Entwurf ein, öffne die Detailseite und klicke im Browser auf Zurück. Der Entwurf sollte erhalten bleiben. Öffne den SPA-Einstieg, um den Start mit clientseitigem Rendering zu sehen. Bei einem eigenen Buildprofil passe die Pfade zum Programm und zur Ausgabe an. [Navigation-Story](http://127.0.0.1:4387/navigation/) · [SPA-Einstieg](http://127.0.0.1:4387/?render=spa) · [Webmodul](/de/libraries/web/)

## Rebuild and reload during development {#live-reload}

From the SDK root, start the debug development server.

```sh
cargo run --locked --offline -p ffcrate-web-storybook -- dev 127.0.0.1:0
```

Open the address printed by the server. Port `0` picks a free port, so another worktree can run the same command concurrently. To open Storybook from another device on your network, supply the development machine's LAN address and a port, and open the printed URL on that device.

If your Rust toolchain has no bundled WebAssembly linker, set `CARGO_TARGET_WASM32_UNKNOWN_UNKNOWN_LINKER` to the absolute path of an installed `wasm-ld` before starting the server.

The server watches scene, SDK and asset sources and publishes a complete build after a successful export. The browser reloads its current URL, which starts a new Wasm session. If a build fails, the page keeps the last successful export and shows a notice while the compiler errors stay in the terminal. The development page skips service-worker registration. Use the release export to exercise offline installation.

## Halten Sie das erste Rendern konsistent {#hydration}

Rendere für SSR das erste HTML mit derselben Route, demselben Theme, denselben Modelldaten und Knotenschlüsseln, die der Browser bei der Hydration liest. Starte Browser-Effekte nach dem Einbinden der Ansicht. Gib jeder Serveranfrage einen eigenen Zustand und halte private Antworten aus dem öffentlichen Service-Worker-Cache heraus.

## Überprüfen Sie eine Offline-Bereitstellung {#offline}

Stelle die App über HTTPS am eingestellten Basispfad bereit. Sende Wasm als `application/wasm`. Lade eine Seite und warte, bis der Service Worker sie kontrolliert. Trenne dann die Verbindung und lade eine öffentliche Route neu. Stelle nach dem Verbinden einen neuen Build bereit und prüfe seine Assets. Ein Worker kontrolliert nur URLs in seinem Geltungsbereich. Teste deshalb am geplanten Pfad. [Geltungsbereich des Service Workers](https://web.dev/learn/pwa/service-workers#scope)

## Wechseln Sie zu einem nativen Host {#mobile}

Prüfe Berechtigungen, Bildschirmtastatur und Screenreader-Aktionen im nativen Storybook. Die Smartphone-Vorschau hilft bei Layout und Safe Areas. Die Plattformintegration läuft auf einem Gerät oder Simulator. [Lektion zum mobilen Host](/de/guides/ship/mobile-host/)
