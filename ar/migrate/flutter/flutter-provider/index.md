# Provider / ChangeNotifier ⁇ FFCrate

المكتبة؛ يمكن نقلها

548 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/rrousselGit/provider)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Provider, MultiProvider, context.read` | الخدمات والسياق |
| `ChangeNotifier, notifyListeners, Selector` | `StoreSignal, use_sync_external_store` |

## انقل الوظيفة

اختيار مالك البيانات وعمر كل مقدم خدمات النقل حسب الخدمات، والبيانات من خلال الطلقات الضوئية، والوثيقة use_sync_external_store، ووضع القيم المحسوبة في أجهزة الانتقاء النظيفة.

### الإعالة والميراث

نقل المعالين ومجالات حياتهم، معاني تغيير الأشجار، انظر من خلال السياق أو صورة خارجية.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**التحقّق من التغييرات**

Substitute one provider under the dough tree.

[مرجع المثال](/ar/libraries/hooks/#api)

### المعلم والمستهلك

إعداد طلقة غير قابلة للاشتعال قبل إخطار وإخراج غير مرئي من دورة الحياة، نقل المُنتقِل عرض الحقول المنشودة.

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

Update the value off-stage and remove the consumer.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من إنشاء حالة واحدة على النطاق المطلوب، واشتراكين مستقلين، وتخليص المستمع بعد إغلاقه.

## ما يدعمه FFCrate

The semantics of inherited rebuild Flutter are different: keep the desired behavior and measure updates in place.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://pub.dev/packages/provider)
