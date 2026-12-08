# Portal

انقل المحتوى المثبّت إلى طبقة في النافذة نفسها وأبقِ حالته باستخدام GlobalId ثابت.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/portal/) · [مثال على البناء](/playground/embed/components/portal/)

## JSX

```rust
use ffcrate::{GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, floating: bool, editor: Node) -> Node {
    let id = GlobalId::new(cx.action("editor"));
    let layer = floating.then(|| Layer::anchored(anchor, Placement::Below));
    view! { <Portal id={id} layer={layer}>{editor}</Portal> }
}
```

## مثال

```rust
use ffcrate::{Align, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn portal(cx: &mut Scope<'_>) -> Node {
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));
    view! {
        <Column align={Align::Center} gap={12.0}>
            <Button key={move_it} action={move_it} label="Moving the field"/>
            <Portal id={GlobalId::new(34)} layer={layer}>
                <Input key={33} width={205.0} placeholder="Blackness at transfer"/>
            </Portal>
        </Column>
    }
}
```

## الطرائق

- `new` (`(GlobalId, impl Into<Node>)`) - بطاقة هوية ومحتويات فرعية محمولة.
- `layer` (`Layer`) - الناتج في طبقة المواقع المحددة مسبقا.
- `Layer::anchored / Layer::centered` (`(u64, Placement) / ()`) - Positioning relative to the anchor or center of the window.

### نقل المحرر الحالي

أدخل البلاك جاك، تحريكه إلى طبقة وراءه. حافظ على نفس `GlobalId` والمفاتيح داخل المترو. ما الفرع من المشهد هو الآن خلق Portal يمكن أن تتغير.

### حدود الهوية

واحد `GlobalId` يشير إلى شجرة تحتية واحدة في النافذة. Select مكان خروج واحد على الصورة. `Layer::anchored` يربط محتوى الإنتاج مع الغطاء، و `Layer::centered` يضعها في الوسط.

[Rust API](/api/rust/ffcrate/struct.Portal.html)
