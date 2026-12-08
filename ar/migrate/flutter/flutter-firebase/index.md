# FlutterFire / Firebase ⁇ FFCrate

SDK ; Needs an adapter

9282 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/firebase/flutterfire)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `FirebaseAuth, authStateChanges` | ميناء الترخيص والصورة الخارجية |
| `FirebaseFirestore, FirebaseStorage, rules` | الدعم أو تكييف الخدمات |

## انقل الوظيفة

(ب) قاعدة إطفاء منفصلة، (فيث)، (فايرستور)، (الخزن)، (المحللين) والرسالة، وفر عقود (كلاود) إلى الخدمات والمكيفين، ونقل كل خدمة فرعية وبيانات مستقلة.

### دورة الدخول والتجديد

أنقذوا المُقدّم و اتفاق الشيك/الجديد، ميناء (أو آي) لا يُغيّر تصريح الخدمة.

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

check the expired token and update the two observers.

[مرجع المثال](/ar/libraries/hooks/#api)

### مشعل ناري، تخزين ومساندة

القواعد الخارجية، المعاملات، SDK وتُوفَّر الأحداث وحماية البيانات باعتبارها متطلبات اختبار منفصلة.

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

تحقق من الفشل القراء، وكتابة الصراع، وانتشار المرض.

## تحقّق من النتيجة

تحقق من الضجة بعد إعادة التشغيل، وتدخل في الخلفية، ودفع التصاريح والقواعد الأمنية في مشروع الاختبار.

## ما يدعمه FFCrate

لا توجد قاعدة إطفاء مخصصة SDK في FFCrateويتوقف الدعم المقدم إلى خدمة معينة على واجهتها الرسمية.

[توثيق FFCrate](/ar/api/#ffcrate-auth-session) · [المصدر الرئيسي](https://firebase.google.com/docs/flutter/setup)
