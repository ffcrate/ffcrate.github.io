# Tauri Store ⁇ FFCrate

المكتبة؛ التغطية الجزئية

515 337 نانوغرام @tauri-apps/plugin-store downloads for 2026-11-26 — 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-store)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Store.deserialize, LazyStore, entries` | قابلة للاختبار |
| `onKeyChange, set, save` | `StoreSignal, use_sync_external_store` |

## انقل الوظيفة

Export the former JSON Store under the scheme version. Match values and lazy/default behavior, import to the ffcrate-storage مع العلامة الذرية.

### بيانات المخزون والصادرات المحايدة

وفر المفاتيح وأنواعها، عد التصدير على النسخة الفردية، واستبعد الأسرار من المجموعة العامة.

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

تفقد النسخة المجهولة وإنقاذ Unicode.

### الاشتراك في البيئات وتسجيلها

نشر الصورة بعد تطبيق التغييرات على المخزن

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

غيّر الوضع من النافذة الثانية.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من أول ركض خالي من الملفات، إعادة تشغيل عندما توقف، وإنقاذ النسخ القديمة.

## ما يدعمه FFCrate

Native Store FFCrate does not automatically read the JSON plugin.

[توثيق FFCrate](/ar/libraries/storage-options/) · [المصدر الرئيسي](https://v2.tauri.app/plugin/store/)
