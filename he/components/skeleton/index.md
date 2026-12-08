# Skeleton

שמרו מקום לתוכן בזמן שהוא נטען.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/skeleton/) · [דוגמה:](/playground/embed/components/skeleton/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, loading: bool) -> Node {
    if loading {
        view! { <Skeleton width={150.0} height={18.0}/> }
    } else {
        view! { <Text text="Data uploaded"/> }
    }
}
```

## דוגמה

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn skeleton(cx: &mut Scope<'_>) -> Node {
    let loading = use_state(|| true);
    let toggle = on_press(|e| loading.update(e, |value| !value));
    let (content, label) = if *loading.get() {
        (
            view! {
                <Column align={Align::Start} gap={8.0}>
                    <Skeleton width={139.0}/>
                    <Skeleton width={98.0}/>
                </Column>
            },
            "Finish the charging",
        )
    } else {
        (view! { <Text text="The summary is ready"/> }, "Load again")
    };
    view! {
        <Column align={Align::Center} gap={12.0}>
            {content}
            <Button key={toggle} action={toggle} label={label}/>
        </Column>
    }
}
```

## שיטות

- `height / width` ( `f32`) - גודל הכובע עבור האלמנט העתידי.
- `radius` ( `f32`) - סיבוב. עבור כובע עגול, להגדיר רוחב שווה וגובה.

### שמירה על גודל

הפעל את המנעולים באותם מקומות שבהם יופיעו הכותרת, הטקסט והתמונה.בדוגמה, הפסק את ההורדה ולבדוק כיצד המנעולים משתנים לפי התוכן.

### אנמיה וסמנטיקה

ציורים מקומיים ו- web לוקחים בחשבון את העדפה של תנועה מופחתת. מצב ההורדה ניתן להכריז על ידי טקסט ליד האזור.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.skeleton)
