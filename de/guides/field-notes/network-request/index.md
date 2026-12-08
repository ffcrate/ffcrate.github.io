# Datei herunterladen und Inhalt prüfen

Starte einen HTTP-Download per Schaltfläche und zeige die Datei an, sobald der Host ihren Hash geprüft hat.

[Netzwerk, Dateien und lokaler Zugriff](/de/guides/field-notes/index.md)

## Download ausprobieren {#try-the-request}

Wähle `Fetch field brief`. Beim ersten Start lädt die Vorschau die Textdatei von dieser Website. Suche im Netzwerk-Tab des Browsers nach einer Anfrage, deren Pfad mit `field-brief.txt` endet. Nach dem Download und der Hash-Prüfung erscheint der Text. Beim nächsten Besuch kann dasselbe Browserprofil die geprüfte Datei erneut verwenden.

## Anfrage senden und auf Antwort warten {#send-a-command-from-a-press}

An `action` erkennt `Scene::update`, welche Schaltfläche gedrückt wurde. Markiere die Anfrage als laufend und lege `WindowCommand::System` in die Befehlsliste. Der Host lädt die Datei asynchron und schickt eine Aktion mit dem Ergebnis zurück. Deaktiviere die Schaltfläche bis dahin, damit der Request nicht doppelt startet.

```rust src/lib.rs
fn network(model: &Model, window: u64, busy: bool) -> Node {
    let brief = read(model, window, "brief");
    view! {
        <View padding={14.0} gap={10.0} radius={12.0} background={CARD} border={LINE}>
            <Heading level={2} text="Latest field brief" font_size={20.0} color={INK} bold={true} />
            <Text text={if brief.is_empty() { "Download the brief for the next crossing." } else { brief }}
                wrap={true} font_size={14.0} color={MUTED} />
            <Button key={FETCH} action={FETCH} enabled={!busy} variant={ButtonVariant::Primary}
                label={if busy { "Fetching…" } else { "Fetch field brief" }} />
        </View>
    }
}
```

## Geprüfte Datei lesen {#read-the-verified-result}

Stelle den Download mit einer ID, dem erwarteten SHA-256-Hash und einer Größenbegrenzung in die Warteschlange. Wenn der Host `Queued` meldet, fordere ihn zum Fortsetzen auf. Die Antwort `Complete` bezeichnet die gespeicherte Datei. Lies sie als Browser-Blob und zeige den UTF-8-Text, wenn alle Bytes da sind. Wenn du die Beispieldatei austauschst, ändere den Hash und vergib eine neue Download-ID.

```rust src/lib.rs
fn start_download() -> Request {
    let download = Download::new(
        BRIEF_ID,
        "/assets/field-notes/field-brief.txt",
        "field-brief.txt",
        BRIEF_SHA256,
        BRIEF_LIMIT as u64,
    )
    .expect("valid course download");
    queue().enqueue(QUEUED, &download)
}

fn queue() -> Client {
    Client::new("ffcrate-field-brief-v1").expect("valid course namespace")
}

fn next_download(reply: &Reply) -> Option<Request> {
    let progress = Progress::from_reply(reply)?;
    match progress.state {
        State::Queued => Some(queue().control(ADVANCED, BRIEF_ID, Control::Advance)),
        State::Complete => BrowserBlob::read(BRIEF_READ, &progress.locator?, 0, BRIEF_LIMIT),
        _ => None,
    }
}
```

## Fehler behandeln {#handle-failure}

Hebe den Wartezustand auf und zeige den Fehler, wenn die Verbindung abbricht, der Server die Anfrage ablehnt oder der Hash abweicht. Der Netzwerkstatus hilft bei der Diagnose. Ob die Datei bereitsteht, ergibt sich aus der Antwort auf die Anfrage. [Netzwerk API](/de/api/#ffcrate-network) · [Speicheroptionen](/de/libraries/storage-options/)
