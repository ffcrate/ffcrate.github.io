# Combine ⁇ FFCrate

SDK ; Needs an adapter

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Publisher, sink, AnyCancellable` | الصور الخارجية |
| `switchToLatest, debounce, receive(on:)` | عملية تحديد الهوية والقيادات المضيفة |

## انقل الوظيفة

إزالة النشر/المختصر والجدول الزمني وأي شيء يمكن إلغاؤه، تحويل الناتج المرغوب إلى رسائل أو تخزين طلقات غير مقصودة من المالك، وإنقاذ الأخطاء والعضلات الرطوبة.

### النشر والبالوعة والإلغاء

دعم مشاركة دورة الحياة ونوع الخطأ، عندما تنشرين بشكل متواتر، تحديد أي صور مطلوبة

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**التحقّق من التغييرات**

Remove the screen and make sure no changes come after closing.

[مرجع المثال](/ar/libraries/hooks/#api)

### المشغلون وتغيير التدفق

ومن الواضح أنه يتصور تغيير المصدر النشط وضبط خط التسليم، ولا يطبق صاحب وحدة التفتيش المشتركة إلا الرد المطلوب.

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

بعد تغيير الاشتراك، تحقيق نتيجة متأخرة.

## تحقّق من النتيجة

Replay delayed delivery, abolish, and terminated failed publisher, which issues a response after the scene is closed.

## ما يدعمه FFCrate

وتُنقذ المركبة في موقع سويفت أو يعاد كتابتها بموجب عقد.

[توثيق FFCrate](/ar/libraries/worklets/) · [المصدر الرئيسي](https://developer.apple.com/documentation/combine)
