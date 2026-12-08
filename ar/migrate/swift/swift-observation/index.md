# Swift Observation ⁇ FFCrate

يمكن نقل المعايير والمعايير

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Observable, @State, withObservationTracking` | الدولة والنطاق، الحساب بالصورة |
| `Observation callbacks, @Bindable` | `StoreSignal, use_sync_external_store` |

## انقل الوظيفة

جمع صورة غير قابلة للنقاش من دولة ما، وكتابة العمل بدلاً من تقاسم الرابط القابل للتعديل، وللاطلاع على الملاحظات خارج الشجرة، use_sync_external_store.

### النموذج والولاية والقراءة

خذ المدخلات المتغيّرة من الشيء الذي تراقبه واختيار حالة واحدة يكفي كحالتك الخاصة

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**التحقّق من التغييرات**

تحقق من تغيير غرضين مستقلين.

[مرجع المثال](/ar/libraries/hooks/#api)

### العلاقة بالنموذج الحالي

وفي حين يُنقذ مصدر سويفت، يُنشر صورة مطبعية بعد التغيير، ويُبقي على الاشتراك في الحدود ويوضحه.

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

غيّر النموذج خارج الشاشة وتأكد من تحديثه.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

إعادة تشغيل الشاشة بعد الاستعاضة عن الهدف، ومقارنة تحديث فرادى المشتركين، وتجديد القيمة.

## ما يدعمه FFCrate

لا يوجد تعقب تلقائي للقراءة من @Observable in Rust.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://developer.apple.com/documentation/observation)
