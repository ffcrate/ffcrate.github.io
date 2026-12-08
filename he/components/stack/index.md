# Stack

הניחו רכיבים זה מעל זה, למשל כיתוב על תמונה.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/stack/) · [דוגמה:](/playground/embed/components/stack/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, artwork: Node, label: Node) -> Node {
    view! {
        <Stack height={168.0}>
            {artwork}
            {label}
        </Stack>
    }
}
```

## דוגמה

```rust
use ffcrate::{Align, ColorRole, ImageFit, Node, hooks::Scope, view};

fn stack(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Stack height={140.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column padding={12.0} align={Align::Start}>
                <Text text="Project Atlas" padding={8.0} radius={8.0} background_role={ColorRole::Surface}/>
            </Column>
        </Stack>
    }
}
```

## שיטות

- `child / children` ( `Node / collection Node`) - הוסף שכבות מהתחתית ועד העליונה.
- `width / height` ( `f32`) - אזור overlay זמין בפיקסלים לוגיים.

### סדר הציור

הניחו את התמונה הראשונה ואת לוח המידע עם הקוטב השני.

### מיסים מקומיים

ניתן להגדיר את גודל Stack דרך `width` ו `height`. עבור שכבה שצריכה להיות קבועה על הכפתור מעל כל הסצנה, להשתמש Popup.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.stack)
