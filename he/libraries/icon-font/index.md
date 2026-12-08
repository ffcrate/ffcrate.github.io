# סמלים ו־Icon Studio

המירו קווי מתאר של SVG לגופן TrueType, השוו בין הגליפים לקבצים המקוריים וצרו שמות סמלים מטופסים.

macOS: Windows

כלי שורת הפקודה ממיר קווי מתאר של SVG לגופן ולגליפים בעלי שם ב־Rust. ב־Icon Studio השוו מקור וגליף ברשתות נגללות.

רשמו כמה גופני סמלים באפליקציה אחת ובחרו גודל וצבע לכל שימוש בגליף.

## התחלה מהירה

מהשורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-icon-font --bin ffcrate-icon -- \
  --family "Factory Navigation" --enum NavIcon \
  --out target/docs-icons/navigation.ttf --bindings target/docs-icons/navigation.rs \
  --preview-dir target/docs-icons/originals \
  apps/storybook/assets/icon-source/arrow-left.svg \
  apps/storybook/assets/icon-source/arrow-right.svg \
  apps/storybook/assets/icon-source/sidebar.svg
```

באייקונים היעד/דוקס יופיע טופס, הצהרת Rust והצג התוצאה.

## JSX

```rust
use ffcrate::{Align, ColorRole, IconSize, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Column align={Align::Center} gap={8.0}>
            <Icon glyph={glyph} icon_size={IconSize::L} color_role={color}/>
            <Button key={toggle} action={toggle} label="Change glyph"/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Button key={toggle} action={toggle} label="Glyph from TTF"
                leading={<Icon glyph={glyph} color_role={color}/>}/>
    }
}
```

## Rust API

### קומפלציה

- [`compile`](/api/rust/ffcrate_icon_font/fn.compile.html) - בונה TTF ו Rust תיאור ממקורות מקומיים.
- [`Options`](/api/rust/ffcrate_icon_font/struct.Options.html) משפחה, שם enum ופונט הבסיס הקיים.
- תוצאות [`Pack`](/api/rust/ffcrate_icon_font/struct.Pack.html)AB ו- glyph נתונים.

### חיבור ועיצוב

- [`register_font`](/api/rust/ffcrate/desktop/fn.register_font.html) - מחבר את הגופן שלך ביישום Native.
- [`IconGlyph`](/api/rust/ffcrate/trait.IconGlyph.html) סוג של התכתובת של הסמל ושל המשפחה.
- [`Node::icon`](/api/rust/ffcrate/struct.Node.html#method.icon) - צייר גליף עם נושא וגודל.

## הגבלות

- כאשר משולבים, לתת את הסטטי TrueType ל --base. הצבע של המקורי SVG נשאר במקור להשוואה והגליף המיוצר יורש את הצבע של הקוטבים.
