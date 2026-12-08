# Slint Model / ModelRc ⁇ FFCrate

مؤشرات الأداء والمعايير؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ModelRc, VecModel, set_row_data` | طلقات نارية |
| `for model, ListView` | FlashList or VirtualRows |

## انقل الوظيفة

يستعاض عن &quot; ModelRc &quot; بنسخة سريعة من البيانات، وعن الصف رقمي برسالة إلى مالك المشهد، مع تحديد هوية الخط بوضوح واختيار &quot; فلاش ليست &quot; أو &quot; فيرتال راو &quot; .

### النموذج والتحديثات والمفاتيح

أبلغ المستهلكين عندما تغير النموذج أبقوا على لوحة التحرير على المفتاح وليس الرقم القياسي القابل للتغيير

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

Insert the line at the beginning after editing the third.

[مرجع المثال](/ar/libraries/hooks/#api)

### الترميم والافتراض

يرجى وصف طول الخط وطريقة الحصول على الخطوط المرئية، وحصر الخيار بمعزل عن الموقف.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**التحقّق من التغييرات**

Scroll to the middle and change the composition of the model.

[مرجع المثال](/ar/components/virtual-rows/)

## تحقّق من النتيجة

تحقق من الصف الذي يُدخل أو يُزيل في المنتصف، تحرك وحرر الخيط المرئي بعد التنظيف.

## ما يدعمه FFCrate

ويعاد كتابة الأحداث المتعلقة بنقطة المسار النموذجي والنماذج المؤجلة يدويا.

[توثيق FFCrate](/ar/libraries/layout/) · [المصدر الرئيسي](https://docs.slint.dev/latest/docs/rust/slint/trait.Model)
