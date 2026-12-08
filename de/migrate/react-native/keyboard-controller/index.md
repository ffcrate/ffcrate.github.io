# Tastatur-Controller FFCrate

Bibliothek · Kann umgezogen werden

3.769 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/kirillzyusko/react-native-keyboard-controller)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `KeyboardStickyView, KeyboardChatScrollView` | `KeyboardStickyView, KeyboardChatScrollView` |
| `KeyboardAwareScrollView, useKeyboardHandler` | `ScrollView, KeyboardStickyView, viewport` |

## Funktion portieren

Sammeln Sie das Formular auf KeyboardStickyView, verwenden Sie KeyboardChatScrollView für den Chat. Speichern Sie den Listenanker, wenn Sie Nachrichten hinzufügen, und begrenzen Sie das Feldwachstum.

### Sticky Composer und Chat

Identifizieren Sie den alleinigen Eigentümer der Tastaturvergütung, senden Sie Nachrichten und Entwürfe an stabile Tasten.

`keyboard.rs`

```rust
use ffcrate::{KeyboardChatScrollView, KeyboardStickyView, Node, view};

fn conversation(messages: impl IntoIterator<Item = Node>, draft: &str) -> Node {
    KeyboardChatScrollView::new(701, messages)
        .gap(6.0)
        .with_composer(KeyboardStickyView::new(
            view! { <Field key={702} action={703} label="Message" value={draft} /> },
        ))
        .into()
}
```

**Änderungen überprüfen**

Fokus unten, interaktives Verstecken und Doscroll-Check auf iOS und Android .

### Form und komplexe Felder

Bei Tastaturereignissen verwenden Sie Host-Messungen, begrenzen Sie das Feldwachstum auf die Höhe. Überprüfen Sie separat die verschachtelte Schriftrolle des Textfeldes.

`text_area.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn text_area(cx: &mut Scope<'_>) -> Node {
    let note = use_state(|| String::from("Review the layout\nCheck the item count"));
    let edit = on(ActionKind::Change, |e| {
        note.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Note of" multiline value={note.get().as_str()}/>
            <Text text={format!("Lines: {}", note.get().lines().count())}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Geben Sie viele Zeilen am unteren Rand des Formulars ein und scrollen Sie innerhalb des Feldes.

[Referenz zum Beispiel](/de/components/text-area/)

## Ergebnis prüfen

Überprüfen Sie den reibungslosen Lift auf beiden mobilen Hosts, IME-Änderung, interaktive Verschleierung und Geräterotation.

## Was FFCrate unterstützt

Berücksichtigen Sie das Verhalten der Tastatur eines bestimmten Betriebssystems und der Host-API-Version.

[FFCrate-Dokumentation](/de/libraries/controls/) · [Primärquelle](https://kirillzyusko.github.io/react-native-keyboard-controller/)
