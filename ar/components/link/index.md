# Link

افتح صفحة أو موردًا باستخدام دلالة رابط HTML.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/link/) · [مثال على البناء](/playground/embed/components/link/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, url: &str) -> Node {
    view! { <Link href={url}><Text text="Open the catalogue"/></Link> }
}
```

## مثال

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

## الطرائق

- `href` (`impl Into<String>`- المسار النسبي أو العنوان المطلق HTTP (S).
- `text / accessible_name` (`impl Into<String>`) - نسمي مرجعا في النص العادي أو الاسم المتاح.

### عنوان التعيين

Select رابط للانتقال إلى وثيقة أو صفحة.استخدم النص الذي يتم فهم عنوان الانتقال.سيتم تناسب الأمر الحالي على الشاشة Button.

### مسار

يزيل الويب الهرمي الرابط من `href`.المضيف Storybook يلتقط الانتقالات المعتادة على مساراته، والعنوان الخارجي يغادر المتصفح.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.link)
