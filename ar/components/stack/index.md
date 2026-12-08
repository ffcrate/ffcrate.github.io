# Stack

ضع العناصر فوق بعضها، مثل تسمية على صورة.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/stack/) · [مثال على البناء](/playground/embed/components/stack/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, artwork: Node, label: Node) -> Node {
    view! {
        <Stack height={168.0}>
            {artwork}
            {label}
        </Stack>
    }
}
```

## مثال

```rust
use ffcrate::{Align, ColorRole, ImageFit, Node, hooks::Scope, view};

fn stack(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Stack height={140.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column padding={12.0} align={Align::Start}>
                <Text text="Project Atlas" padding={8.0} radius={8.0} background_role={ColorRole::Surface}/>
            </Column>
        </Stack>
    }
}
```

## الطرائق

- `child / children` (`Node / collection Node`) - يضاف طبقات من أسفل إلى القمة.
- `width / height` (`f32`) - المساحة المنفقة المتاحة في البيكسات المنطقية.

### إجراءات الرسم

وضع الصورة أولاً و لوحة المعلومات مع العقد الثاني.

### الضريبة المحلية

يمكن تعيين الحجم Stack من خلال `width` و `height`.للمساحة التي يجب أن تكون ثابتة على الزر على المسرح بأكمله، استخدم Popup.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.stack)
