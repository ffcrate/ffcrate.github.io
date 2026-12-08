# Bloc / flutter_bloc ⁇ FFCrate

المكتبة؛ يمكن نقلها

12,496 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/felangel/bloc)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Bloc, Cubit, emit` | Scene reducer and message types |
| `BlocBuilder, BlocListener, buildWhen` | الصورة حسب المحل، النطاق، use_effect |

## انقل الوظيفة

ويُستعاض عن بلوك بويلدر باشتراكه في جلسة تصويرية، ويُستعاض عن بلوكليسينر بأثر تطهيري، ويُستعاض عن المستودع بخدمة من النوع.

### المناسبات والولايات والإمبراطورية

Comparison states and events, keeping the order of their processing, write commands and network effects from the clean part.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**التحقّق من التغييرات**

تشغيل نفس تاريخ الرسالة ومقارنة النتيجة.

### BlocBuilder, Consumer and Side Effects

وتقرأ الشاشة الصورة، وتُجري أعمال الملاحة والناكر قيادة منفصلة، وتستخدم الإسقاط المطلوب للحد من المستجدات.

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

الصورة الجديدة تستكمل وحدة التفتيش المشتركة دون إلغاء القيادة القديمة.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

قارن تسلسل الولايات عندما يتسارع الحدثان ويغلق الشاشة

## ما يدعمه FFCrate

ويجب تحديد الأولوية حسب نوع الحدث وديبونس في التذييل.

[توثيق FFCrate](/ar/libraries/core/) · [المصدر الرئيسي](https://bloclibrary.dev/)
