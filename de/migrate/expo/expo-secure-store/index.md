# Expo SecureStore → FFCrate

Bibliothek · Teilabdeckung

12.116.240 npm · expo-secure-store Downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-secure-store)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `setItemAsync, requireAuthentication` | ffcrate-secrets und lokale Autorisierung |
| `keychainService, access groups, backup` | Umsiedlung innerhalb einer genehmigten Lagereinrichtung |

## Funktion portieren

Verschieben Sie die logischen Namen und Schlüsselbeschränkungen in ffcrate-secrets . Organisieren Sie bei älteren Einträgen eine überprüfbare Migration in einer Version, die den gleichen Zugriff auf Keychain oder Keystore hat.

### Schlüssel und Zugangspolitik

Match Namespace, Key und Host: Überprüfen Sie die Verfügbarkeit von System-Tresoren und die Vertragsreautorisierung.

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

Überprüfen Sie auf unzugängliche Tresore, Biometrie-Abbruch und Schlüsselentfernung.

### Wechsel zwischen Keychain- und Key Store-Versionen

Exportieren Sie nur die Version und das Statuszeichen. Bewegen Sie die Geheimnisse durch das interne API in der App mit dem richtigen Zugriff oder fordern Sie einen erneuten Eintrag an.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Änderungen überprüfen**

Überprüfen Sie das Upgrade mit der gespeicherten Sitzung und die Ablehnung mit einem nicht verfügbaren Schlüssel.

## Ergebnis prüfen

Überprüfen Sie, ob Sie biometrische Daten neu installieren, aktualisieren und ändern und keine Geheimnisse in herkömmliche Speicher exportieren.

## Was FFCrate unterstützt

Keychain-Gruppen und Android-Aliase hängen von der Identität der App ab. Der Browser verspricht nicht das gleiche Sicherheitsmodell.

[FFCrate-Dokumentation](/de/api/#ffcrate-secrets) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/securestore/)
