# Gtk-rs ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

360 2 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/gtk-rs/gtk4-rs)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `gtk4::Widget, gio::ListModel, composite template` | Node, View and stage |
| `glib::clone!, connect_*, MainContext` | use_effect, StoreSignal and host |

## انقل الوظيفة

(د) توفير نموذج بيانات Rust وإبراز نظام GTK الملزم، ونقل شاشة واحدة مع المخططات واللفتات والاشتراكات إلى Scene، وإحالة إجراءات نظام GTK من خلال واجهة.

### Objects GTK and Rust -views

يمكن إعادة استخدام جوهر هذا المجال Rustالأجسام المتفرقة من طراز gtk4 Rust هياكل وبناء وحدة معلومات جديدة من البيانات.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**التحقّق من التغييرات**

A One fixture gives the same key and line text.

### Rc, glib::clone and subscriptions

لا تُنقل مُشيري (جي تي كي) إلى الشجرة إستخدمي الطلقة و الإشارة على الحدود Rust مضيف، إزالة الاتصال عندما أغلق.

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

Change the original model after closing and check for no call.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من أمر التركيز، (دراج) و (إسقاط)، أغلقي الهاتف، و تحديث البيانات بعد العودة.

## ما يدعمه FFCrate

بالنسبة لـ (لينكس) الأصلية، استخدموا مضيفاً رائداً، ويمكن تجميع مُضيفي الحشد والدعم من السكان الأصليين من موقع مشترك.

[توثيق FFCrate](/ar/libraries/core/) · [المصدر الرئيسي](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/)
