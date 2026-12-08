# TanStack Virtual ⁇ FFCrate

المكتبة؛ التغطية الجزئية

7،226 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/TanStack/virtual)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `useVirtualizer, estimateSize, measureElement` | المقاييس الافتراضية، وحجم الخط، والمنظر |
| `scrollToIndex, getItemKey, scrollOffset` | FlashList, key and compensate |

## انقل الوظيفة

حرّكوا مفاتيح ثابتة، وفوق النسيج ومركز المرساة، استخدموا الـ(فيرتال رووز) لنفس الطول، وابدأوا بـ (فلاش ليست) للتسجيلات البسيطة.

### النوافذ والقياسات الافتراضية

(أنقذوا تقدير الأشعة فوق البنفسجية والحجم حيث يؤثرون على الـ(أكس) بالنسبة للطول المتغير، تأكدوا القياسات بعد تغيير حجم النافذة

`virtual_rows.rs`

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

**التحقّق من التغييرات**

Compare the fast scroll list of changing altitudes.

[مرجع المثال](/ar/components/virtual-rows/)

### البرمجيات والبرمجيات

ربط الرقم القياسي بالعينة الحالية، وعند إدراجه على القمة، استعيد الموقع على بطاقة الهوية والتحيز النسبي.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**التحقّق من التغييرات**

Filter half of the list, go back to the previous record.

[مرجع المثال](/ar/components/flash-list/)

## تحقّق من النتيجة

أدر السطور فوق المنطقة المرئية وقم بقفزة التفاح، أكرر مع عدة مرتفعات

## ما يدعمه FFCrate

وإذا كان الافتراض الأصلي يقيس عناصر تعسفية، فإنه ينقل قواعد القياس ويقابلها بصورة منفصلة.

[توثيق FFCrate](/ar/libraries/layout/) · [المصدر الرئيسي](https://tanstack.com/virtual/latest)
