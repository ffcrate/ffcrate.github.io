# Progress

Zeige den erreichten Fortschritt oder laufende Arbeit bei unbekannter Gesamtmenge.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/progress/) · [Eingebautes Beispiel](/playground/embed/components/progress/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, fraction: f32) -> Node {
    let id = cx.action("reading");
    view! { <Progress key={id} value={fraction} label="Reading the report"/> }
}
```

## Beispiel

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn progress(cx: &mut Scope<'_>) -> Node {
    let percent = use_state(|| 25_u32);
    let advance = on_press(|e| percent.update(e, |n| (n + 25).min(100)));
    view! {
        <Column gap={12.0}>
            <Progress key={18} value={*percent.get() as f32 / 100.0}
                      text={format!("{}%", percent.get())}/>
            <Button key={advance} action={advance} label="Added 25%"/>
        </Column>
    }
}
```

## Methoden

- `value` ( `f32` ) - Die endgültigen Zahlen sind auf den Bereich 0....1 beschränkt.
- `size` ( `ProgressSize` ) - Die Höhe von 4, 8 oder 12 logischen Pixeln.
- `text / label` ( `impl Into<String>` ) - Sichtbare Signatur und separater zugänglicher Name.
- `color / loading` ( `ColorRole / bool` ) - Rolle der Farb- und Streifenanimation.

### Bekannte Mengen

Übertragen Sie den Anteil der durchgeführten Arbeit von 0 auf 1. Zum Beispiel verwenden Sie für 60 von 100 Aufzeichnungen `value(0.6)`.

### Unbekannte Mengen

Lassen Sie die Werte leer, bis der Server das Ergebnis bereitet und die Operationsgröße unbekannt ist. `loading(true)` fügt die Bands in den gefüllten Teil hinzu, wenn der Anteil bereits bekannt ist.

[Rust API](/api/rust/ffcrate/struct.Progress.html)
