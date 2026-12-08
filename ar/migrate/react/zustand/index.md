# زوايس ⁇ FFCrate

المكتبة؛ يمكن نقلها

59,165 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/pmndrs/zustand)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `create, vanilla store, subscribe` | `use_sync_external_store, StoreSignal` |
| `useStore(selector), shallow, persist` | use_memo and the versioned state |

## انقل الوظيفة

رفع مخزن Rust - مع حالة من نوعها، وإعادة الصورة المختارة التي لا يمكن تحملها للمشتركين عن طريق use_sync_external_store، والاستمرار في وضع صيغة مستنسخة.

### إنشاء متجر ومجموعة واشتراكات

التصويب وقراءة الصورة بشكل نظيف نموذج المتجر يمكن أن يظل مستقلاً Rust نوع.

**Исходная интеграция**

```tsx
import { create } from "zustand";

const useRevision = create<{ value: number; refresh: () => void }>(
  set => ({ value: 0, refresh: () => set(state => ({ value: state.value + 1 })) }),
);
export function Revision() {
  const { value, refresh } = useRevision();
  return <button onClick={refresh}>Revision {value}</button>;
}
```

**API FFCrate для переноса**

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

وينبغي أن يصل المستجدات خارج هذا العنصر إلى المشترك دون إعادة إنشاء الشاشة.

[مرجع المثال](/ar/libraries/hooks/#api)

### المختارون والمستمرون

توفير المشتقات عن طريق المدخلات، ومواصلة نقل المفتاح والنسخة والاختيار الميداني قبل فتح تطبيق جديد.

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

تحقق من الطلقة الجزئية والنسخة غير المتوافقة من القبو.

## تحقّق من النتيجة

غيّر الحقلين المستقلين وتأكد من أن المستهلك الثاني لا يستكمل في البداية

## ما يدعمه FFCrate

ويحدد الطلب نظام التسلسل والإطارات المتوسطة والمصدر الزمني.

[توثيق FFCrate](/ar/libraries/hooks/#api) · [المصدر الرئيسي](https://zustand.docs.pmnd.rs/)
