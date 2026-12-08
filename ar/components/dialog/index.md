# Dialog

أبقِ تركيز لوحة المفاتيح داخل الحوار وأعده إلى عنصر الفتح عند الإغلاق.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/dialog/) · [مثال على البناء](/playground/embed/components/dialog/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, shown: bool, confirm: u64) -> Node {
    if shown {
        view! {
            <Dialog id={GlobalId::new(cx.action("finish"))} title="Complete the task?">
                <Button key={confirm} action={confirm} label="Complete."/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## مثال

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

## الطرائق

- `new` (`GlobalId Title and content`- يُركّزُ حانةَ الميداليةَ ويَستعملُ العنوانَ كa اسم.
- `on_dismiss` (`u64`) - أثر طلب الإغلاق.
- `dismiss_on_outside` (`bool`- يسمح لك بإغلاق الحوار بالنقر على الخلفية.

### تأكيد أو شكل قصير

إعطاء الحوار عنوان محدد واثنين من الأوامر المفهومة.فتحها من `Scene::update`.تخزين وحذف وإغلاق تغيير قيمة حالة واحدة في النموذج.

### التركيز والخلفية

يحصر مربع الحوار تركيز لوحة المفاتيح في طبقته عند فتحه. عند إغلاقه يعود التركيز إلى العنصر الذي فتحه. عالج `on_dismiss` ليغلقه مفتاح Escape.

[Rust API](/api/rust/ffcrate/struct.Dialog.html)
