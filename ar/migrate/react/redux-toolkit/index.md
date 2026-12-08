# مجموعة الأدوات الحمراء/معهد RTK Query ⁇ FFCrate

المكتبة؛ التغطية الجزئية

11,249 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/reduxjs/redux-toolkit)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `createSlice, createReducer, dispatch` | الرسالة، تخفيض صافي |
| `Provider, useSelector, createApi` | Context, use_memo, data port |

## انقل الوظيفة

مثّل الإجراءات وبياناتها بتعدادات Rust والمخفّضات بدوال. أبقِ المحدّدات وترتيب البرمجيات الوسيطة، وانقل إبطال الوسوم والتراجع في RTK Query بصورة مستقلّة.

### شريحة، إجراءات، تخفيض

إنقاذ الأعمال الرطبة، يستعاض عن الشظايا العليمة بتغيير حقول Rust داخل المخفض أو بنسخة من الدولة.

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

Play Select and leave on the same inputs.

### Provider, selectors and RTK Query

ويصبح الطلقة المصدرية مدخلاً من المختارين.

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

تقديم الإجراء والفحص للمختارين الحاليين، والإعادة إلى العمل والإلغاء عند المغادرة.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

استنساخ التسلسل المسجل للإجراءات ونتائج تحول متفائل عندما يفشل الخادم

## ما يدعمه FFCrate

FFCrate ويعطي هذا الطلب نموذجاً واشتراكات، وينفذ نظام &quot; ريدوكس &quot; و &quot; مخبأ &quot; معتاد.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://redux.js.org/toolkit/rtk-query/overview)
