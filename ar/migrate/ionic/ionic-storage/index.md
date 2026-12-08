# @ionic/storage ⁇ FFCrate

المكتبة؛ التغطية الجزئية

456 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/ionic-team/ionic-storage)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Ionic Storage create, drivers, keys` | التصدير والتخزين |
| `get, set, remove, ready` | الطلقات الضوئية والتوافر المخزني |

## انقل الوظيفة

وفروا مساحة الاسم، والكيمياء الرئيسية، والصادرات الصريحة لبيانات التطبيق الحالي، وفصلوا قاعدة البيانات المحلية، والأفضليات، والأسرار، وربطوا مخزن بروزر بالمنشأ.

### سائق، نوع القيمة والهجرة

حدد السائق الحقيقي الذي تختاره، وحافظ على أنواع وقواعد المفتاح المفقود حتى يتم كتابته لطبقة جديدة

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

Export one entry from SQLite and from the browser driver and comparison.

### الرصد والإنعاش

اجعلي الأحذية الأولية تُخطرين وحدة التفتيش المشتركة بعد اكتمال التسجيل، وتخلصي من المخبأ و الدولة التي تدوم طويلاً.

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

Run without network and restore state after restart.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

التحقق من المستجدات مع بيانات المستخدمين، والواردات المتكررة، ومحركات المنصات المختلفة.

## ما يدعمه FFCrate

الشكل الثنائي للسائق القديم يعتمد على المنصة تفقد نسخة البيانات قبل التبديل

[توثيق FFCrate](/ar/libraries/storage-options/) · [المصدر الرئيسي](https://github.com/ionic-team/ionic-storage)
