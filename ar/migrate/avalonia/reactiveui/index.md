# ReactiveUI ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

8,558 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/reactiveui/ReactiveUI)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ReactiveObject, WhenAnyValue` | use_sync_external_store and memo |
| `ReactiveCommand, WhenActivated, Dispose` | Scene action, use_effect and cleanup |

## انقل الوظيفة

Compare ReactiveCommand, WhenAnyValue, and activation scopes with state and participants. Separately collect reducers, custom side effects, and error handling.

### الدولة المتفاعلة والمختارون

:: تحديث الصورة غير المستقرة للنموذج وفقا للتغييرات المنشودة، والحد من المقارنة مع توقعات الميادين المنشودة.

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

تغييران على التوالي يجب أن يعطيا آخر صورة

[مرجع المثال](/ar/libraries/hooks/#api)

### القيادة الاستباقية والتنشيط

إتاحة قيادة النقل إلى مُمكّن قابل للحساب، وإغلاق باب الاشتراك في منطقة التفعيل للتنظيف.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**التحقّق من التغييرات**

Re-activate the screen and check one participantscription.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

التحقق من أوامر الإلغاء عند الرعاية، وإعادة التلاعب بالممتلكات، والتركيز والخطأ بعد تأخر الانبعاثات.

## ما يدعمه FFCrate

وتستنسخ الجداول الزمنية للمنسقين المقيمين وسلاسل الحساب التفاعلي عند حافة سيناريو معين.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://www.reactiveui.net/docs/)
