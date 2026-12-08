# FFCrate

المكتبة؛ التغطية الجزئية

032 5 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/sindresorhus/electron-store)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `schema, defaults, migrations` | التخزين والتحقق |
| `onDidChange, watch, clear` | طلق ناري |

## انقل الوظيفة

صفي الكيمياء/العجزة وطريق بيانات المستخدم نسخ الطلقة القديمة وإستيراد القيد بالنسخة و وضع الأسرار في مخزن النظام

### الملفوف والكيميائي والمقصور

تطابق الرسم البياني الحالي والمفقود/المفقود. لن تنشر النسخة الجديدة إلا بعد القراءة الكاملة والتحقق.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**التحقّق من التغييرات**

تحميل ملف قديم به حقول فارغة ومفقودة.

### إقامة في عدة نوافذ

نشر مصدر واحد لتحديد المواقع لجميع الحالات، وكتابة عملية إعادة التشغيل كإجراء منفصل.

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

Reset the settings in one window and check the other.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من الواردات بعد انقطاع الدخول، والهجرة الإضافية، وتداولها على أساس ثنائي.

## ما يدعمه FFCrate

The electron-store format and the onDidChange mechanism are not the same as the FFCrate Store.

[توثيق FFCrate](/ar/libraries/storage-options/) · [المصدر الرئيسي](https://github.com/sindresorhus/electron-store)
