# iced_aw → FFCrate

Bibliothek · Teilabdeckung

694 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/iced-rs/iced_aw)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Modal, FloatingElement, ContextMenu` | `Dialog, Popup, Portal` |
| `NumberInput, SelectionList, Tabs` | Feld, Select, Tab-Modell |

## Funktion portieren

Demontage der verwendeten Registerkarten, Datumsauswahl und Karte. Vergleichen Sie Einstellungen und Ereignisse mit FFCrate-Komponenten und gängigen Designoptionen mit semantischen Rollen.

### Modale und Dropdown-Elemente

Reduzieren Sie Sichtbarkeit, Verankerung und Schließung auf ein explizites Modell.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Änderungen überprüfen**

Öffnen Sie oben auf einem anderen Panel und überprüfen Sie die Rückgabe des Fokus.

[Referenz zum Beispiel](/de/components/dialog/)

### NumberInput, SelectionList und Tabs

Verschieben Sie die Zahlengrenzen, Schritt und Anfangszustand. Wechseln Sie die Registerkarten als Aktion eines separaten Bereichs.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Änderungen überprüfen**

Geben Sie den Wert außerhalb des zulässigen Bereichs ein und gehen Sie zurück zum vorherigen Tab.

## Ergebnis prüfen

Überprüfen Sie die Richtung des Tabs, die Größe der Felder, die Datumsauswahl durch die Pfeile und die Schließung der Modalschicht.

## Was FFCrate unterstützt

Die Widgets und Einstellungen sind unterschiedlich. Überprüfen Sie die Optionen separat.

[FFCrate-Dokumentation](/de/libraries/controls/) · [Primärquelle](https://github.com/iced-rs/iced_aw)
