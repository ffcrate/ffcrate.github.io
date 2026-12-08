# Row

סדרו רכיבי ילד זה לצד זה ויישרו אותם לרוחב הציר.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/row/) · [דוגמה:](/playground/embed/components/row/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, caption: &str) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text="Parts"/>
            <Spacer class="flex-1" />
            <Text text={caption}/>
        </Row>
    }
}
```

## דוגמה

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn row(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={12.0}>
            <Text bold={true} text="Project Atlas"/>
            <Spacer flex={1.0}/>
            <Text color_role={ColorRole::Positive} text="in work"/>
        </Row>
    }
}
```

## שיטות

- `align` (`Align`) - היערכות ורטיאלית בתוך שורה.
- `gap` ( `f32`) - אינטרוול בין אלמנטים שכנים.
- `child / children` (`Node / collection Node`) - סדר האלמנטים תואם את סדר התוספת.

### זרימת האופק

עבור חתימות עם סמלים להשתמש `Align::Center`, כך כי אלמנטים של גובהים שונים יש אמצע מעמיק משותף.

### התאמה לרוחב

הקלד את החתימה `flex(1.0).wrap(true)`, אם יש לקחת את שאר הקו ולהוביל אותו.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.row)
