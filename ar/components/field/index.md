# Field

أضف للحقل تسمية ونص مساعدة ورسالة تحقق.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/field/) · [مثال على البناء](/playground/embed/components/field/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let note = use_state(String::new);
    let edit = on(ActionKind::Change, |e| note.set(e, e.action.value.clone()));
    view! { <Field key={edit} action={edit} label="Party number" value={note.get().as_str()}/> }
}
```

## مثال

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn field(cx: &mut Scope<'_>) -> Node {
    let code = use_state(|| String::from("42"));
    let edit = on(ActionKind::Change, |e| {
        code.set(e, e.action.value.clone())
    });
    let valid = code.get().parse::<u64>().is_ok_and(|n| n > 0);
    view! {
        <Field key={edit} action={edit} label="Project number" required value={code.get().as_str()}
               help={if valid { "The positive whole number" } else { "" }}
               error={if valid { "" } else { "Enter a number more than zero." }}/>
    }
}
```

## الطرائق

- `new` (`(u64, u64, impl Into<String>)`) - Key, Change action and signature.
- `value / placeholder` (`impl Into<String>`) - Meaning and hint inside an empty field.
- `kind` (`InputKind`) - Text, numerical or dates input to the DOM.
- `required / read_only / enabled` (`bool`) - Mandatory, accessible editing and activation.
- `help / error` (`impl Into<String>`) - Input hint or verification result.
- `multiline` (`() → Field`) - ينتخب محررا متعدد الخطوط.

### التوقيع والحالة

استخدم Field للتوقيع والتقليد والخطأ بجانب حقل واحد. في DOM يتم ربط التوقيع والوصف بالعنصر ويتم نقل `required` إلى المتصفح.

### أهمية والتحقق

حفظ القيمة في النموذج إرسال `error` بعد التحقق. يحل الخطأ استبدال الإشارة. `InputKind::Number` و `Date` يختار نوع الحقل الواحد في DOM ، وتتحقق التطبيق الأصلي من قيمة الخط في المشهد.

[Rust API](/api/rust/ffcrate/struct.Field.html)
