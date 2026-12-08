# Switch

فعّل إعدادًا أو أوقفه واعرض حالته الحالية.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/switch/) · [مثال على البناء](/playground/embed/components/switch/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let sounds = use_state(|| true);
    let toggle = on_press(|e| sounds.update(e, |value| !value));
    view! { <Switch key={toggle} action={toggle} label="The sound of notifications" checked={*sounds.get()}/> }
}
```

## مثال

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn switch(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let toggle = on_press(|e| enabled.update(e, |value| !value));
    view! {
        <Column align={Align::Center}>
            <Switch key={toggle} action={toggle} label="Automotive Update" checked={*enabled.get()}/>
        </Column>
    }
}
```

## الطرائق

- `new` (`(U64, U64, text and bool)`) - Key, action, signature and state on.
- `enabled` (`bool`) - يسمح لك بتغيير الظروف.

### إعدادات فورية

استخدم المعلمات مثل "عرض التصنيفات." في `Press` تحديث قيمة الكرة في النموذج وتطبيق الإعداد على بقية الشاشة.

### الاسم المستدام

يصف التوقيع الإعداد في كلا الموقفين. في DOM يتم الإعلان عن القيمة بشكل منفصل من خلال الرموز المتبدلة.

[Rust API](/api/rust/ffcrate/struct.Switch.html)
