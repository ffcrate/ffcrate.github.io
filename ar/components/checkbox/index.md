# Checkbox

اعرض حالة محدّدة أو غير محدّدة أو مختلطة، مثل «تحديد الكل».

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/checkbox/) · [مثال على البناء](/playground/embed/components/checkbox/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let archived = use_state(|| false);
    let toggle = on_press(|e| archived.update(e, |value| !value));
    view! { <Checkbox key={toggle} action={toggle} label="Enable the archive" state={*archived.get()}/> }
}
```

## مثال

```rust
use ffcrate::{Align, CheckState, Node, component, hooks::Scope, view};

#[component]
fn checkbox(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let toggle = on_press(|e| checked.update(e, |value| !value));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={*checked.get()}/>
            <Checkbox key={41} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={42} action={0} label="The report is closed." state={true} enabled={false}/>
        </Column>
    }
}
```

## الطرائق

- `new` (`(u64, u64, text, impl Into<CheckState>)`) - Key, action, signature and status.
- `CheckState` (`Unchecked / Checked / Mixed`) - ثلاث ولايات من المؤشر: تستخدم إدارة الشؤون الإدارية قيما زائفة وحقيقية ومختلطة.
- `enabled` (`bool`- تبديل التوافر.

### اختيار مستقل

الحفاظ على الكتلة في النموذج. عند `Press` إعادة حساب القيمة ونقلها إلى الترتيب التالي.

### حالة مختلطة

عرض `CheckState::Mixed` في العنوان عند اختيار جزء من الخطوط.القاعدة التالية التي تنقر عليها تعريف التطبيق، على سبيل المثال، حدد كل إذا تم اختيار جزء واحد فقط.

[Rust API](/api/rust/ffcrate/struct.Checkbox.html)
