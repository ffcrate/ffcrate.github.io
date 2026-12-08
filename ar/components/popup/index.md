# Popup

افتح طبقة خفيفة بجوار عنصر التحكّم المرجعي.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/popup/) · [مثال على البناء](/playground/embed/components/popup/)

## JSX

```rust
use ffcrate::{GlobalId, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, shown: bool) -> Node {
    if shown {
        view! {
            <Popup id={GlobalId::new(cx.action("popup"))} anchor={anchor} placement={Placement::Below}>
                <Text text="Data ready."/>
            </Popup>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## مثال

```rust
use ffcrate::{ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popup(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| view! {
        <Popup id={GlobalId::new(28)} anchor={trigger} on_dismiss={dismiss}>
            <Text text="Design · Research · Writing" padding={12.0} background_role={ColorRole::Surface}/>
        </Popup>
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Categories" />
            {layer}
        </View>
    }
}
```

## الطرائق

- `new` (`(GlobalId, u64, impl Into<Node>)`) - Stable layer ID, anchor key and contents.
- `placement` (`Placement`) - Preferred side of panel placement.
- `on_dismiss / pass_through_on_outside` (`u64 / bool`) - إجراءات الإغلاق والانتقالات الخارجية.

### التكامل مع عنصر

حفظ مفتاح الزر وعرض Popup عند تنشيطه. يتم حساب الموقف فيما يتعلق بالمنطقة المرئية للنوافذ. في المثال، حدد الجانب وفتح الطبقة.

### النقر الخارجي والانتهاء

إزالة `on_dismiss` لإزالة الطبقة من الشجرة على الهروب أو النقر الخارجي. `pass_through_on_outside(true)` يسمح لنفس النقر بتنشيط العنصر المجاور.

[Rust API](/api/rust/ffcrate/struct.Popup.html)
