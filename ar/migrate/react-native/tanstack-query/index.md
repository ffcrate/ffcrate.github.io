# TanStack Query ⁇ FFCrate

المكتبة؛ التغطية الجزئية

50,805 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/TanStack/query)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `queryKey, queryFn, enabled` | مفتاح مطبوع وطلب الهوية |
| `staleTime, gcTime, initialData` | سياسة النقدية والتجديد في الميزانية |
| `useMutation, onMutate, invalidateQueries` | "العمل، الطلقة الدوارة" "العنوان" |
| `QueryClientProvider, HydrationBoundary` | المخزن، الاشتراك، صورة الخادم |

## انقل الوظيفة

أبقِ مفاتيح الاستعلام وقواعد تقادم البيانات. أعطِ الطلبات المنتظرة والفاشلة حالات واضحة، وحدّد التعديلات التي يمكن تأجيلها دون اتصال.

### مفتاح الطلب وتنفيذه

The view consumes one pending, failed or ready result for the active order. Keep query keys, freshness and cancellation in the caller.

```tsx
import type { UseQueryResult } from "@tanstack/react-query";

export function Order({ result }: { result: UseQueryResult<{ title: string }> }) {
  if (result.isPending) return <p>Loading order…</p>;
  if (result.isError) return <p>{result.error.message}</p>;
  return <h1>{result.data.title}</h1>;
}
```

`order_result.rs`

```rust
use ffcrate::{Node, view};

fn order(result: Option<Result<&str, &str>>) -> Node {
    match result {
        None => view! { <Text text="Loading order…"/> },
        Some(Err(message)) => view! { <Text text={message}/> },
        Some(Ok(title)) => view! { <Heading level={1} text={title}/> },
    }
}
```

**التحقّق من التغييرات**

Feed the same pending, failed and ready results to both views and compare their text.

### النقدية والوقت الطويل الأجل والجدول العام

حددوا وقت تخزين وتخزينها بشكل منفصل، ويحد الشارب الذكري من الذاكرة، وينفذ التواريخ، وتحديث المعلومات الأساسية، وطريقة التقديم حولها.

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**التحقّق من التغييرات**

Simulate fresh recording, rotting and displacement on the limit.

### الحملات والإعاقات

يرجى وصف رقعة التفاؤل، ودعمها، والمفاتيح المتأثرة، واستخدام التسلسل أو الإيقاع على الخادم لإجراء تغييرات موازية.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**التحقّق من التغييرات**

Return 409 during the optimistic update and comparison the list recovery.

### الاشتراك والصورة الأولى

(ج) ربط وجهة النظر بإحدى الطلقات الرئيسية، والخادم لا يملأ سوى البيانات المضمونة مسبقاً، واستخدام الحدث المضيف لإعادة التجديد عند العودة.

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

وتُحذف الاشتراك عند المغادرة، نتيجة التسجيل الخاص والزبون الأول هي نفس النتيجة.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

افتح مستهلكَين للاستعلام نفسه، وتحقّق من إعادة استخدام الطلب والإلغاء وتجديد الاشتراك. افصل الشبكة أثناء تعديل واختبر إعادة المحاولة أو التراجع.

## ما يدعمه FFCrate

يوفّر FFCrate ذاكرة تخزين للموارد وحالة الشبكة. يتولّى التطبيق دمج الاستعلامات المتكرّرة وإبطال النتائج وإعادة المحاولة والتراجع عن التعديلات المتفائلة.

[توثيق FFCrate](/ar/api/#ffcrate-cache) · [المصدر الرئيسي](https://tanstack.com/query/latest/docs/framework/react/overview)
