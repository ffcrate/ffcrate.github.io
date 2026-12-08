# Entwurf speichern und wiederherstellen

Speichere eine bearbeitete Notiz in einer Datei und lies sie nach dem Neuladen wieder ein.

[Netzwerk, Dateien und lokaler Zugriff](/de/guides/field-notes/index.md)

## Speichern, neu laden und wiederherstellen {#try-a-round-trip}

Gib `Check the east gate` ein und wähle `Save draft`. Lade die Seite neu oder setze die Vorschau zurück. Der Editor startet leer. Wähle `Restore draft` und prüfe, ob deine Notiz zurückkommt. Mit `Remove draft` löschst du die Datei.

## Entwurf beim Bearbeiten im Modell halten {#separate-the-editor-and-the-file}

Das mehrzeilige `Field` zeigt den Entwurf aus dem Modell über seine Eigenschaft `value` an. Eingaben ändern das Modell im Speicher. Beim Wiederherstellen ersetzt der Dateiinhalt diesen Wert. Sende beim Speichern eine Kopie des Entwurfs und zeige die Bestätigung, sobald der Host fertig geschrieben hat. Das Beispiel sperrt Eingaben während Dateioperationen, damit ein später Lesevorgang frische Eingaben nicht überschreibt.

```rust src/lib.rs
fn session(model: &Model, window: u64, busy: bool, can_lock: bool) -> Node {
    let lock_button = can_lock
        .then(|| view! { <Button key={LOCK} action={LOCK} label="Lock notes" enabled={!busy} /> });
    let actions = view! {
        <Row class="flex-wrap items-center gap-2">
            <Button key={SAVE} action={SAVE} label="Save draft" variant={ButtonVariant::Primary}
                enabled={!busy && !read(model, window, "draft").is_empty()} />
            <Button key={RESTORE} action={RESTORE} label="Restore draft" enabled={!busy} />
            <Button key={CLEAR} action={CLEAR} label="Remove draft" enabled={!busy} />
            {lock_button}
        </Row>
    };
    view! {
        <View padding={14.0} gap={10.0} radius={12.0} background={CARD} border={LINE}>
            <Heading level={2} text="Session draft" font_size={20.0} color={INK} bold={true} />
            <Field key={EDIT} action={EDIT} label="Crossing notes" multiline={true}
                value={read(model, window, "draft")} placeholder="Note any changes on the route" enabled={!busy} />
            {actions}
        </View>
    }
}
```

## Speicherort der Datei wählen {#choose-the-storage-scope}

Die Datei gehört zur Origin dieser Website und zum Browserprofil. Bleibe beim Neuladetest bei derselben Adresse und demselben Profil. In einer Desktop-App speicherst du den Entwurf mit `ffcrate_files::File` im Datenverzeichnis. Wenn sich das Format ändert, speichere eine Versionsnummer, damit spätere Releases alte Dateien lesen können. Halte die Freigabe im Arbeitsspeicher. [Dateisystem-Spezifikation](https://fs.spec.whatwg.org/) · [Dateien und Speicherung](/de/libraries/storage-options/)

```rust src/lib.rs
fn session_file(lesson: FieldLesson) -> BrowserFile {
    let name = match lesson {
        FieldLesson::Authorization => "ffcrate-course-private-draft-v1.txt",
        _ => "ffcrate-course-draft-v1.txt",
    };
    BrowserFile::new(name).expect("a plain file name")
}

fn saved_draft(lesson: FieldLesson, action: u64, draft: &str) -> Option<Request> {
    let file = session_file(lesson);
    match action {
        SAVE => file.write(DRAFT_WRITTEN, draft.as_bytes()),
        RESTORE => Some(file.read(DRAFT_READ)),
        CLEAR => Some(file.delete(DRAFT_REMOVED)),
        _ => None,
    }
}
```

## Prüfen, welcher Entwurf zurückkommt {#test-recovery}

Wähle `Restore draft`, solange es keine Datei gibt. Speichere dann eine Notiz, ändere den Text und wähle erneut `Restore draft`. Der gespeicherte Text sollte die ungespeicherten Änderungen ersetzen. Lösche die Datei und prüfe, ob beim nächsten Wiederherstellen kein Entwurf gefunden wird.
