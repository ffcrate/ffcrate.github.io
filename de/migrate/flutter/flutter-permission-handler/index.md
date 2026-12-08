# permission_handler → FFCrate

Bibliothek · Teilabdeckung

2.174 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/Baseflow/flutter-permission-handler)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Permission.status, request, permanentlyDenied` | Typisierte Ergebnisse und Fähigkeiten |
| `openAppSettings, manifest keys` | BuildProperties und Host Status Update |

## Funktion portieren

Vergleichen Sie Berechtigungstypen mit Bildern und Anforderungen über das FFCrate-Systempaket.

### Status, Überprüfung und Untersuchung

Unterscheiden Sie zwischen Auflösung, Verfügbarkeit des Betriebs und Handlungsbedarf in den Betriebssystemeinstellungen. Hoststatus wird mit der Schnittstelle abgeglichen.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Änderungen überprüfen**

Simulate verweigert, nicht verfügbar und wiederholte Anfragen.

### Manifest und Rückkehr aus Einstellungen

Überprüfen Sie die obligatorischen Erklärungen und lesen Sie den Status erneut, wenn Sie zurückkehren, entfernen Sie die Beobachtung, wenn Sie den Bildschirm löschen.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Änderungen überprüfen**

Ändern Sie die Auflösung in den Einstellungen und gehen Sie zurück zum Formular.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie die erste Anforderung, das Opt-Out, den eingeschränkten Zugriff und den erneuten Eintrag, nachdem Sie die Berechtigung in den Einstellungen geändert haben.

## Was FFCrate unterstützt

Die Rechte hängen von der Host- und OS-Version ab. Überprüfen Sie die Systemmanifestationen, die Sie benötigen.

[FFCrate-Dokumentation](/de/api/#ffcrate-system) · [Primärquelle](https://pub.dev/packages/permission_handler)
