# Input

حرّر سطرًا نصيًا وأرسل التغييرات إلى المشهد.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/input/) · [مثال على البناء](/playground/embed/components/input/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let value = use_state(String::new);
    let edit = on(ActionKind::Change, |e| value.set(e, e.action.value.clone()));
    view! { <Input key={edit} action={edit} text={value.get().as_str()} placeholder="Find an order."/> }
}
```

## مثال

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn input(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        query.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={9.0}>
            <Input key={edit} action={edit} accessible_name="Find a project" placeholder="Project" text={query.get().as_str()}/>
            <Text text={format!("Search: {}", query.get())}/>
        </Column>
    }
}
```

## الطرائق

- `key / action` (`u64`) - مفتاح التحرير المستقر والأحداث الهوية.
- `text / placeholder` (`impl Into<String>`) - Meaning in the construction of the scene and a hint in an empty field.
- `document` (`RichDocument`- المحتوى المطبعي في صانعي الأم والكنفاس.

### القيمة القصيرة

استخدم رقم الطلب والبحث والملاحظة في طريق واحد إرسال `key` و `action` بحيث تركز التحرير وتحديث حقل النموذج المطلوب.

### الاسم والحدث

إضافة `accessible_name` أو استخدام Field مع توقيع مرئي.عندما يتلقى اتجاه المشهد `ActionKind::Change` مع النص في `Action::value`.يمكن إدخال مربع واحد.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.input)
