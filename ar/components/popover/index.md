# Popover

اعرض لوحة بعنوان ومحتوى تفاعلي بجوار عنصر مرجعي.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/popover/) · [مثال على البناء](/playground/embed/components/popover/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, content: Node) -> Node {
    let id = GlobalId::new(cx.action("summary"));
    view! { <Popover id={id} anchor={anchor} label="Project summary">{content}</Popover> }
}
```

## مثال

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popover(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Popover id={GlobalId::new(29)} anchor={trigger} label="Project Atlas" on_dismiss={dismiss}>
                <Text text="87 items completed"/>
            </Popover>
        }
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Project details" />
            {layer}
        </View>
    }
}
```

## الطرائق

- `new` (`(GlobalId, key, name and other words Node`) - Self-layer, anchor, name and contents.
- `placement` (`Placement`- حزب قريب من المرساة.
- `on_dismiss` (`u64`) - طلب إغلاق الفريق.

### تفاصيل حول السجل

عرض موجز قصير أو ما يتصل به من إجراءات بجانب الزر، أعطِ الفريق عنواناً ومحتوى مدمج.

### حالة الطبقة

الحفاظ على حالة الانفتاح في المشهد وإزالة Popover عن طريق العمل `on_dismiss`.إذا كنت ترغب في تأكيد أن هناك حاجة إلى استجابة قبل العودة إلى الخلفية، استخدم Dialog.

[Rust API](/api/rust/ffcrate/struct.Popover.html)
