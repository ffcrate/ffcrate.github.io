# RxJS ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

31,727 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/ReactiveX/rxjs)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Observable, BehaviorSubject, unsubscribe` | `use_sync_external_store, StoreSignal` |
| `switchMap, combineLatest, debounceTime` | هوية الاستفسار، وظيفة نظيفة، توقيت |

## انقل الوظيفة

نقل سلوك كل أنبوب كعقد، حدد مفتاح التبديل كإلغاء لوظيفة سابقة، و(كونكاتماب) كسؤال،

### طلقات نارية واشتراكات مقاصة

ضع المكيّف بين المجرى و الطلقة، تنشر فقط القيم التي يمكن أن تغيّر الواجهة، و الغير مقترض من اشتراكات دورة الحياة.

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

وقّع بعد الحدث الأول، تحقق من القيمة الأولية والإلغاء.

[مرجع المثال](/ar/libraries/hooks/#api)

### الجمع والإجابات العتيقة

نقل ظروف الإلغاء وتحويل المصادر - ينبغي أن يكون دمج المدخلات وتصفيف الاستجابة مهاما منفصلة.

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

File two requests and one late result.

## تحقّق من النتيجة

مقارنة الأثر عند الجواب، الإلغاء، التراجع، خطأ المصدر الوحيد.

## ما يدعمه FFCrate

المكتبة الشاملة القابلة للرصد والجداول الزمنية لنظام RxJS غير متاحة في FFCrate.

[توثيق FFCrate](/ar/libraries/worklets/) · [المصدر الرئيسي](https://rxjs.dev/guide/overview)
