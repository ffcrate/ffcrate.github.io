# Apollo Client ⁇ FFCrate

المكتبة؛ التغطية الجزئية

781 19 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/apollographql/apollo-client)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `gql, useQuery, errorPolicy` | Port GraphQL, DTO and Result |
| `InMemoryCache, typePolicies, fetchPolicy` | جدول الكيانين والمشاركة في التصوير |

## انقل الوظيفة

انقذوا عمليات شركة (غراف كيل) وعقود الخطأ ابحثوا عن سياسات الفصيلة وشرطة النسيج واعترضوا على الهوية

### العمليات والأخطاء

أما الاستفسارات والمتغيرات في مكيِّف API، وتعامل هيئة غرافكيل على أنها بيانات وأخطاء حتى عند 200.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**التحقّق من التغييرات**

Return HTTP 200 with errors, then partial data. Compare the display policy.

### النقدية والتطبيع

أبقِ معرّفات الكائنات وقواعد الدمج ثابتة. نفّذ إبطال ذاكرة التخزين واشتراكات GraphQL في المكيّف.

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

Update the entity found in the card and two lists.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

التحقق من الكيانات المرجعية، والهبات، والبطلان الكيميائي، والأخطاء التي ارتكبتها شركة غراف كيل على متن الطائرة HTTP 200.

## ما يدعمه FFCrate

The ffcrate-network وتتحقق شركة GraphQL من مدى توافر نقطة النهاية، وهي لا توفر زبوناً أو مخبأاً أو اشتراكات شبيهة بـ &quot; أبولو &quot; .

[توثيق FFCrate](/ar/api/#ffcrate-network) · [المصدر الرئيسي](https://www.apollographql.com/docs/react/caching/overview)
