# Row

ضع العناصر جنبًا إلى جنب وحاذها عبر الصف.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/row/) · [مثال على البناء](/playground/embed/components/row/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, caption: &str) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text="Parts"/>
            <Spacer class="flex-1" />
            <Text text={caption}/>
        </Row>
    }
}
```

## مثال

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn row(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={12.0}>
            <Text bold={true} text="Project Atlas"/>
            <Spacer flex={1.0}/>
            <Text color_role={ColorRole::Positive} text="in work"/>
        </Row>
    }
}
```

## الطرائق

- `align` (`Align`) - التواؤم العمودي في الصف الواحد.
- `gap` (`f32`- فترات بين العناصر المجاورة.
- `child / children` (`Node / collection Node`) - ترتيب العناصر يتوافق مع ترتيب الإضافة.

### تدفقات أفقية

وضع الشخصيات والأسماء والأزرار على طول.للموقّعات مع الأيقونات استخدام `Align::Center` بحيث العناصر من ارتفاع مختلف لديها وسط عمودي مشترك.

### التكيف على العرض

اكتب التوقيع `flex(1.0).wrap(true)` إذا كان يجب أن تأخذ بقية الخط وتكون محملة.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.row)
