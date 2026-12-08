# AndroidX Paging ⁇ FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `PagingSource, Flow<PagingData>, LoadState` | طلب أساسي، معلّق ونتائج |
| `LazyPagingItems, itemKey, placeholders` | (الرؤية) مفتاح التسجيل، (سيلتون) |

## انقل الوظيفة

فصل مفتاح PagingSource و RemoteMediator من القائمة. Post page status, errors and stable IDs to the scene, show downloaded FlashList strings.

### الجهة الرئيسية ودولة لواد

وفروا أماكن العمل، وحجم الصفحات، وأخطاء جديدة/تالية منفصلة، ووصف الجدول الزمني للتداخل في الصفحات حسب الهوية.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**التحقّق من التغييرات**

Add a duplicate page and repeat after-error.

### مواد كسولة ومرسى

نُظّم بشكل منفصل مالك المكان والسجلات المسجلة، ونحتفظ بالمرسى بواسطة بطاقة هوية عند تحديد مؤشرات التغييرات.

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

الاختبار يُستهل على التنظيف عندما يُحمّل ببطء.

[مرجع المثال](/ar/components/virtual-rows/)

## تحقّق من النتيجة

نعيد ترتيب الأمور بعد إعادة الاتصال، ونُقلت من المفتاح السابق، ونكرر بعد فشل التذييل.

## ما يدعمه FFCrate

وهناك افتراضات، ولا تزال هناك عمليات تنصيب، وإلغاء الطلب، وكتابة قواعد البيانات المحلية مطبقة.

[توثيق FFCrate](/ar/libraries/layout/) · [المصدر الرئيسي](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
