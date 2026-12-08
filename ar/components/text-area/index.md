# TextArea

حرّر عدّة أسطر. يزداد ارتفاع المحرّر حتى حد معيّن ثم يُمرّر النص الأطول داخله.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/text-area/) · [مثال على البناء](/playground/embed/components/text-area/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let comment = use_state(String::new);
    let edit = on(ActionKind::Change, |e| comment.set(e, e.action.value.clone()));
    view! { <TextArea key={edit} action={edit} height={120.0} text={comment.get().as_str()}/> }
}
```

## مثال

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn text_area(cx: &mut Scope<'_>) -> Node {
    let note = use_state(|| String::from("Review the layout\nCheck the item count"));
    let edit = on(ActionKind::Change, |e| {
        note.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Note of" multiline value={note.get().as_str()}/>
            <Text text={format!("Lines: {}", note.get().lines().count())}/>
        </Column>
    }
}
```

## الطرائق

- `height` (`f32`) - الارتفاع الأولي للمنطقة المتعددة الخطوط.
- `text / document` (`String / RichDocument`) - محتوى أولي عادي أو شكلي.
- `action` (`u64`تحديث خط المحرّر وحدثه بالمفتاح

### مقدمة طويلة

Select TextArea للتعليقات متعددة الأوقات.معدل محدث عبر `Change`.في النموذج، استخدم زر إرسال منفصل بحيث يبقى Enter خطًا جديدًا.

### سيناريو تشكيل

يُعد `RichDocument` للنص المنسدّد، والروابط، والأشياء الموجودة في Canvas أو المشهد الأصلي.في DOM، يستخدم منطقة النص مساحة نصية HTML.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.text_area)
