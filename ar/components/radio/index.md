# Radio

اعرض خيارًا واحدًا في مجموعة ذات اختيار متنافر.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/radio/) · [مثال على البناء](/playground/embed/components/radio/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, selected: bool) -> Node {
    let choose = on_press(|e| e.model.set("section", "offset"));
    view! { <Radio key={choose} action={choose} label="Offset printing" checked={selected}/> }
}
```

## مثال

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn radio(cx: &mut Scope<'_>) -> Node {
    let selected = use_state(|| false);
    let choose = on_press(|e| selected.set(e, true));
    view! {
        <Column align={Align::Center}>
            <Radio key={choose} action={choose} label="Design" checked={*selected.get()}/>
        </Column>
    }
}
```

## الطرائق

- `new` (`(U64, U64, text and bool)`) - Key, action, signature and sign of choice.
- `enabled` (`bool`) - هل يمكن تنشيط الخيار؟

### خيار واحد

Radio سحب نقطة واحدة من المجموعة.إذا اخترت المجموعة الكاملة، حدد RadioGroup، إرسال كل ID نقطة والحفاظ على الهوية المختارة في النموذج.

### نقطة مغلقة

إذا لم تكن إجراءً متوفرة، فاحفظ العلامة مرئية وتحديدها `enabled(false)`.في المجموعة، استخدم `Action::target` لتحديد الإجراء.

[Rust API](/api/rust/ffcrate/struct.Radio.html)
