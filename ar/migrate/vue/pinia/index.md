# Pinia ⁇ FFCrate

المكتبة؛ يمكن نقلها

[مصدر المؤشر](https://github.com/vuejs/pinia)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `defineStore, state, actions` | نوع واجراءات المشهد |
| `getters, storeToRefs, $subscribe` | use_memo and use_sync_external_store |

## انقل الوظيفة

نقل الدولة/الإجراءات إلى محطة Rust، وتغادر المحركات بملامح نظيفة، وتتبادل الصور عن طريق الاشتراك، وتنتقل إلى المخزن صراحة أو عن طريق الخدمات، لاستخدامها في السوق خارج المكوّن.

### الحالة والإجراءات

وفر حالة منفصلة لكل متجر وتحولات صريحة، وتطبق الباتش عبر رسائل أو تكتب حقول Rust.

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

Repeat the change and reset of the selected order.

### النوافذ، والاشتراكات، وSR

على إس إس إس إس إس إس إس إس إس إس إس إس إس إس، يَجْعلُه بناء على الطلبِ لذا قِيَمَ المستخدمَ لا تَفْصلُ.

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

فتح دورتين مستقلتين في مجال إصلاح القطاع الخاص ورفع مستوى متجر واحد.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

التحقق من عمليات الطفرة الضمني، والاشتراك الميداني الوحيد، وتغيير النطاق، والتفاعل بين معدل وفيات الرضع.

## ما يدعمه FFCrate

(بلوجينز بينيا) و(فيو ديفتول) لم يُعدموا

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://pinia.vuejs.org/introduction.html)
