# SWR ⁇ FFCrate

المكتبة؛ التغطية الجزئية

32,492 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/vercel/swr)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `useSWR, key, fetcher` | هوية الطلب ومصدر مختار |
| `fallbackData, mutate, revalidateOnFocus` | صورة المصدر، وميناء البيانات وإعادة تنشيطها |

## انقل الوظيفة

أخرج مفتاح الطبخ و الجلاد و تذكر إعادة التثبيت على التركيز/الربط و الطفرة، وأعطوا فرصة للضرب بـ TTL والخطأ الحالي، وحافظوا على القيمة المتفائلة السابقة.

### المفتاح والنتيجة المتأخرة

قم بتبسيط مفتاح التبديل بدون أمر، وحافظ على التحلل وتصفية الرد بواسطة جهاز تحديد الهوية الحالي.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**التحقّق من التغييرات**

Switch the key to completion and check the last entry.

### التثبيت والتحول والبيانات الأولية

فالكايتش، والتجدد، والاستجابة للتركيز، هي حلول منفصلة، وتجميع أول طلقة من نوع SSR من نفس الهباء.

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

ولا يعيد التموين والتركيز اللاحق المعنى القديم.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

ومقارنة بين المكالمات الواردة من اثنين من المشتركين، وعائدات التذاكر، والخطأ غير الخطي، والتفاؤل بالتراجع.

## ما يدعمه FFCrate

عدم إدراج مخصصات الأسلحة الصغيرة والأسلحة الخفيفة من الطراز الآلي في الميزانية FFCrate.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://swr.vercel.app/docs/getting-started)
