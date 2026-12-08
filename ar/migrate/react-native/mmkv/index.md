# React Native MMKV ⁇ FFCrate

المكتبة؛ التغطية الجزئية

8,534 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/margelo/react-native-mmkv)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `MMKV getAllKeys, getString, delete` | التصدير والتخزين |
| `useMMKVString, addOnValueChangedListener` | تخزين وتوقيت use_sync_external_store |

## انقل الوظيفة

في النسخة الحالية، تفريغ مجموعة محايدة من المفاتيح والقيم افتحها في المخزن المؤقت ونشرها بذرية بعد التحقق منها، ونقل الأسرار إلى ffcrate-secrets.

### الأشكال الرئيسية والهجرة

تصدير المفاتيح من خلال تشغيل MMKV. وفّر الأنواع، والقيم الموحدة، والنسخة، وإعادة قراءة قبل النشر.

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

محاولة تكرار بعد انقطاع وتأكد من أن البيانات القديمة لا تزال قابلة للقراءة.

### القراءة والاستماع في الوقت نفسه

اقرأي الطلقة الأولى وأرسلي إشعارات بعد التسجيل الناجح فكّي الأسرار بشكل منفصل من خلال مكيّف آمن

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

Change the value from another screen and make sure the picture is updated.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من إعادة الاستيراد بعد المقاطعة، الأنواع، القيم الكونية، ولا أسرار تشخيصية.

## ما يدعمه FFCrate

FFCrate storage supports mmap on native hosts. MMKV binary format is incompatible.

[توثيق FFCrate](/ar/libraries/storage-options/) · [المصدر الرئيسي](https://github.com/margelo/react-native-mmkv)
