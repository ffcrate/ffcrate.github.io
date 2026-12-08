# VirtualRows

ارسم الجزء الظاهر من قائمة بارتفاع صف ثابت وواجهة صف مخصّصة.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/virtual-rows/) · [مثال على البناء](/playground/embed/components/virtual-rows/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, rows: Vec<Node>) -> Node {
    let key = cx.action("rows");
    view! { <VirtualRows key={key} row_height={42.0} overscan={4}>{rows}</VirtualRows> }
}
```

## مثال

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

## الطرائق

- `row_height` (`f32`- حجم الخيوط الثابتة على طول المحور.
- `overscan` (`usize`) - احتياطي من الصفوف قبل المنطقة الظاهرة وبعدها.
- `children` (`Iterable<Node>`) - Marking of each line.

### محتوى الخط

إرسال عبر `children` بطاقات صغيرة أو خلايا أو أزرار. اسأل `row_height` مع أعلى محتوى في الاعتبار حتى تتبع الخطوط المجاورة نفس الخطوة.

### الحد الأقصى للفترة الافتراضية

يتم تنفيذ الانهيار والجاهل للخطوط المرئية والمخزون.يتم أخذ مفاتيح العقد التفاعلية من معرف السجل.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.virtual_rows)
