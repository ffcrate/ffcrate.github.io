# Kotlin Coroutines / Flow ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

13،822 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/Kotlin/kotlinx.coroutines)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `StateFlow, SharedFlow, collectAsState` | use_sync_external_store and StoreSignal |
| `flatMapLatest, combine, debounce` | هوية الأجيال، طلقات نارية، كتيب |

## انقل الوظيفة

Disassemble StateFlow/SharedFlow and buffer, where to abolish and coroutine scope processing. Give the state to participantrs as a snapshot, run long-term operations in Worklet or host service.

### StateFlow and collectAsState

حدد إذا كان المجرى له قيمة حالية أو مجرد أحداث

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

تحقق من اشتراكك قبل الانبعاث الأول وبعده

[مرجع المثال](/ar/libraries/hooks/#api)

### التحولات والإلغاءات

وبدلاً من التبديل التلقائي للمصدر، تحدد هوية نشطة. وتستخدم البيانات المملوكة والأحداث الفردية المتعلقة بالنتائج في حسابها.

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

Discard the previous result even in case of a cancellation transport error.

## تحقّق من النتيجة

تحقق من التضخم، وإعادة توجيه الإشارات، وإلغاء الرعاية، وتقديم الأخطاء في تعميم مراعاة المنظور الجنساني.

## ما يدعمه FFCrate

إن اختيار المرسل والقمع والإلغاء الهيكلي هي مسؤوليات المكيف.

[توثيق FFCrate](/ar/libraries/worklets/) · [المصدر الرئيسي](https://kotlinlang.org/docs/flow.html)
