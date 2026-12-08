# Link

פתחו דף או משאב עם הסמנטיקה של קישור HTML.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/link/) · [דוגמה:](/playground/embed/components/link/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, url: &str) -> Node {
    view! { <Link href={url}><Text text="Open the catalogue"/></Link> }
}
```

## דוגמה

```rust
use ffcrate::{Align, BuiltinIcon, ColorRole, IconSize, Node, WindowCommand, component, hooks::Scope, view};

#[component]
fn link(cx: &mut Scope<'_>) -> Node {
    let open = on_press(|e| {
        e.commands
            .push(WindowCommand::OpenBrowser("/guides/start/".into()))
    });
    view! {
        <Column align={Align::Center}>
            <Link key={open} action={open} href="/guides/start/">
                <Row align={Align::Center} gap={4.0}>
                    <Text text="The launch guide" color_role={ColorRole::Accent}/>
                    {BuiltinIcon::ExternalLink.render(IconSize::Xs).color_role(ColorRole::Accent)}
                </Row>
            </Link>
        </Column>
    }
}
```

## שיטות

- `href` (`impl Into<String>`) - נתיב גומלין או כתובת HTTP מוחלט (S)
- `text / accessible_name` ( `impl Into<String>`) - תוך מתן התייחסות בטקסט רגיל או שם נגיש.

### כתובת מינוי

בחר קישור כדי לעבור לתוך מסמך או דף.השתמש בטקסט שבו כתובת המעבר מובנת.הפקוד הנוכחי של המסך יתאים לחצן.

### מסלול

הרדפן הסמנטי של האינטרנט מוריד את הקישור מ `href`.הארח Storybook מצא את המעברים הרגילים על מסלוליו, ואת הכתובות החיצוניות עוזבות את הדפדפן.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.link)
