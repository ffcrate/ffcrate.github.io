# FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `getString, getBool, setInt` | مفاتيح التخزين والنسخ |
| `reload, SharedPreferencesAsync` | التنصت |

## انقل الوظيفة

مفاتيح وأصناف غير محملة في إطلاق انتقالي، استيراد إلى متجر مصنف وخزن نسخة الهجرة، الأسرار والبيانات الكبيرة تأخذ من الأفضليات.

### المفاتيح والأنواع

كتابة التقصير والنوع الرئيسي وجود مفتاح وزائفه/0 مختلفان عند قراءة البيانات القديمة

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

تحقق من الملف الجديد بدون مفاتيح وتحديث مع زائف/0.

### اتساق الصورة

للمالكين المتعددين، تزامن القراءة بعد التسجيل أعطى المراقبين فرصة واحدة للنسخة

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

Update the setting from a different window and check both scenes.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من النسخة القديمة من الملف، والقيم الافتراضية، والنفاذ الموازي، وإعادة الاستيراد بعد وقوع حادث.

## ما يدعمه FFCrate

والشكل العام لأفضليات المنبر لا يتوافق مباشرة مع المخزن.

[توثيق FFCrate](/ar/libraries/storage-options/) · [المصدر الرئيسي](https://pub.dev/packages/shared_preferences)
