# GLib / GObject ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

1,778 GitHub ; GLib mirror stars at 2026-12-04. [مصدر المؤشر](https://github.com/GNOME/glib)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `GObject properties, signal, notify` | الصور المطبعة والملفات المسروقة |
| `MainContext, idle_add, GTask` | الفريق العامل |

## انقل الوظيفة

نقل إشارتك، (ماين كونتكس) و(سبورس) إلى دورة حياة المالك

### الممتلكات والإخطار والنموذج

بيانات واضحة من ملكية (جيليب) المكيف الأصلي يرسل الصورة عندما تريد الإخطار، يكسر التنظيف الصلة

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

تحقق من القراءة الأولية للمستمع وإزالته.

[مرجع المثال](/ar/libraries/hooks/#api)

### الدورة الأساسية والمهام الأساسية

أنقذ دورة (غلب) للمضيف القديم إذا كان لا يزال يخدم السطح، نقل المهام على نطاق واسع مع بطاقة هوية ملغية.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**التحقّق من التغييرات**

أكمل النافذة خلال المهمة وتحقق من التنظيف

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من إلغاء (جيتاك) وحذف الزمن و لا مكالمة بعد إغلاقه

## ما يدعمه FFCrate

The main GLib cycle remains in the GTK host. FFCrate يعتمد على دوراته الخاصة

[توثيق FFCrate](/ar/libraries/worklets/) · [المصدر الرئيسي](https://docs.gtk.org/glib/)
