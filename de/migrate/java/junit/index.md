# JUnit → FFCrate

Bibliothek · Benötigt einen Adapter

7.065 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/junit-team/junit-framework)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Test, @ParameterizedTest, @BeforeEach` | `Cargo test, Rust fixtures` |
| `JUnit extensions, UI assertions` | Testkit für Bühne, separater Hostlauf |

## Funktion portieren

Verschieben Sie die Parametertabellen und Vorrichtungen zu Rust, lassen Sie die Vertragstests beider Implementierungen am Rand des alten API.

### Fixtures, Assertions und Parametrisierung

Übertragen Sie Eingaben und Erwartungen, beheben Sie den Zustand zu Beginn jedes Tests. Rust-Fälle sammeln eine Tabelle mit Werten oder Einzeltests.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Änderungen überprüfen**

Vergleichen Sie die Abdeckung eines erfolgreichen Übergangs und Abweichung.

### Integration und Systemgrenze

Java-Servicetests neben dem Server speichern. Für FFCrate überprüfen Sie die Knotensemantik und das Ereignis und bestätigen dann das Betriebssystem.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Führen Sie einen Lauf mit einem echten Fokus und einen ohne Plattformfenster durch.

[Referenz zum Beispiel](/de/components/button/)

## Ergebnis prüfen

Führen Sie ein altes / neues Set mit den gleichen Daten aus, überprüfen Sie auf Teardown und allgemeine Zustandsisolation.

## Was FFCrate unterstützt

JVM-Testerweiterungen und der Zugriff auf JDK werden nur in früheren Modulen verwendet.

[FFCrate-Dokumentation](/de/api/#ffcrate-testkit) · [Primärquelle](https://docs.junit.org/current/user-guide/)
