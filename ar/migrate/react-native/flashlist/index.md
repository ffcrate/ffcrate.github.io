# FlashList ⁇ FFCrate

المكتبة؛ يمكن نقلها

7،260 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/Shopify/flash-list)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `FlashList, renderItem, keyExtractor` | FlashList::new and key to data |
| `getItemType, estimated sizes, maintainVisibleContentPosition` | المرآة الافتراضية، قياس واستعادة المرساة |

## انقل الوظيفة

ابدأ بـ "فلاش ليست" وتحقق من "فيرتال رووز" إذا كنت بحاجة إلى ارتفاع متغير

### البيانات ونوع المفتاح والسطر

حفظ الهوية وطريقة قياس الصفوف، إبقاء الولايات المرئية في سجلها، وضع مختلف أنواع البنود كوظيفة منفصلة.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**التحقّق من التغييرات**

Scroll through the mixed recordings, then rearrange the contents.

[مرجع المثال](/ar/components/flash-list/)

### طول القائمة ومرسى

وإذا كانت المرتفعات مختلفة، تقارن النسخة المقاسة، وتتم معالجة الإضافات على القمة باستخدام مفتاح السجل المرئي وقابلتها.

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

Insert the record above the current one, comparison the scrolling before and after.

[مرجع المثال](/ar/components/virtual-rows/)

## تحقّق من النتيجة

وقياس القائمة الطويلة ومعدل ملء بعد الإصطدام السريع، وإنقاذ الموقع عند إدخال/حذف الخط من القمة.

## ما يدعمه FFCrate

ولا يمكن نقل الألواح الضوئية وتصوير عناصر رد الفعل في فلاش ليتس.

[توثيق FFCrate](/ar/components/flash-list/) · [المصدر الرئيسي](https://shopify.github.io/flash-list/)
