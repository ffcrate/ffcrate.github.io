# Icon

ציירו גליף מערכה מטופסת בגודל ובצבע שנבחרו.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/icon/) · [דוגמה:](/playground/embed/components/icon/)

## JSX

```rust
use crate::ControlIcon;
use ffcrate::{IconSize, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row gap={7.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::M}/>
            <Text text="Verified"/>
        </Row>
    }
}
```

## דוגמה

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

## שיטות

- `Node::icon` (`impl IconGlyph`) - הערך של enum ממערך של סמלים.
- `icon_size` (`IconSize`) - גודל Glyph מ Xs ל Xl.
- `color_role` ( `ColorRole`) - הצבע של מונוכרום glyph.

### גליף טיפוסי

ייבוא ה-enum מהחבילה של האייקון שנוצרה והעברת הערך הספציפי ל `Node::icon`.Type saves the symbol code and font family, so two sets can be used on one screen.

### צבע ושם זמין

`icon_size` מראה גודל וגבולות בו זמנית.צבע קובע את התפקיד של הנושא.התווית ללא טקסט מלווה נותן שם או לשים אותו ב `Button::icon` עם שם הפעולה.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.icon)
