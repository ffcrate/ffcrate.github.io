# Button

Löse eine Aktion mit Text- oder Symbolschaltfläche aus und zeige währenddessen einen Ladezustand.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/button/) · [Eingebautes Beispiel](/playground/embed/components/button/)

## JSX

```rust
use ffcrate::{ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let run = on_press(|e| enabled.set(e, false));
    view! {
        <Button key={run} action={run} label="Start exporting"
                variant={ButtonVariant::Primary} enabled={*enabled.get()}/>
    }
}
```

## Beispiel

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

## Methoden

- `new` ( `(u64, u64, impl Into<String>)` ) - Die Tastentaste, Aktions-ID und sichtbarer Text.
- `variant` ( `ButtonVariant` ) - Die Farbe und das visuelle Gewicht der Aktion.
- `size / shape` ( `ButtonSize / ButtonShape` ) - Dichte und Form. Pill und Square sind ebenfalls verfügbar.
- `enabled / loading` ( `bool / bool` ) - Verfügbarkeit und ausstehende Fertigstellung.
- `selected` ( `bool` ) - Der aktuelle Wert des geschalteten Befehls.
- `leading / trailing` ( `Node` ) - Das Symbol vor oder nach der Signatur.
- `touch_target` ( `bool` ) - Erhöht die minimale Pressfläche.
- `align_content` ( `Align` ) - Horizontale Position von Text und Symbolen innerhalb der Schaltfläche.

### Varianten

Wählen Sie `Primary` für die Hauptaktion, `Secondary` oder `Outline` für die nahe gelegenen Tasten, `Ghost` für die kleine visuelle Gewicht und `Danger` für die Entfernung.

### Größe und Sensor-Eintrag

Die Größen von `Xs` bis `Xl` sind mit einer Höhe von 22, 26, 32, 38 und 44 logischen Pixel verfügbar. Die Eigenschaft `touch_target` erhöht das Gebiet auf 48. Für die gesamte Breite verwenden Sie eine Verbreitete Column. Für die festgelegte Breite stellen Sie die Eigenschaft `width` bei der Zeile Button.

### Zustände

`loading(true)` lässt die Beschriftung sichtbar und verhindert eine erneute Auslösung vor Abschluss der Aktion. `enabled(false)` deaktiviert die Aktion und dämpft die Schaltfläche. Den aktuellen Umschaltzustand übergeben Sie über `selected`.

### Symbole und Tastaturbedienung

Mit `leading` oder `trailing` platzieren Sie ein Symbol vor oder nach der Beschriftung. Für eine Schaltfläche nur mit Symbol verwenden Sie `icon={<Icon …/>}` und geben in `label` einen barrierefreien Namen an. Im Browser und auf dem Desktop aktivieren Eingabe- und Leertaste die Schaltfläche.

[Rust API](/api/rust/ffcrate/struct.Button.html)
