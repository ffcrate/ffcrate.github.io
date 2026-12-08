# ScrollView

Scrolle eine Gruppe von Kindern und behalte die Position, solange der Container eingebunden bleibt.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/scroll-view/) · [Eingebautes Beispiel](/playground/embed/components/scroll-view/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, entries: Vec<Node>) -> Node {
    let list = cx.action("entries");
    view! { <ScrollView key={list} height={220.0}>{entries}</ScrollView> }
}
```

## Beispiel

```rust
use ffcrate::{Node, hooks::Scope, view};

fn scroll_view(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=60)
        .map(|i| view! { <Text text={format!("Entry {i:02}")} height={25.0}/> })
        .collect();
    view! {
        <ScrollView class="p-2 bg-surface" key={10} height={159.0} gap={7.0}>
            {rows}
        </ScrollView>
    }
}
```

## Methoden

- `key` ( `u64` ) — Scrolling Area Identifier.
- `height / flex` ( `f32` ) - Begrenzt die Größe des Scrollfensters.
- `on_scroll_end` ( `u64` ) — Die Aktion von ScrollEnd in einem nativen Renderer. Sie kann beim ersten Rendern erfolgen, wenn der gesamte Inhalt passt.

### Größe der Region

Stellen `height` oder geben `flex(1.0)` in einem Behälter mit begrenztem Höhe. Die Stränge können unterschiedliche Höhe und interaktive Zonen haben.

### Runde und Wiederholung von Render

Verwenden Sie eine stabile `key` Um die Drehposition auf der Bühne zu aktualisieren. Für Hunderte von gleichartigen Linien der festgelegten Höhe verwenden Sie FlashList oder VirtualRows.

### Inertion auf dem Sensor-Display

In den Profilen iOS und Android ziehen Sie die Liste innerhalb des Schaltens und lassen Sie sie schnell los. iOS zieht die Inhalte nach dem Ende und bringt sie flüssig zurück. Profil Android 12+ zieht die Inhalte von der Grenze ab. Wiederholende Berührung stoppt die Bewegung.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.scroll_view)
