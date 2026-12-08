# عناصر مفاعل/عمليات سيرفر ⁇ FFCrate

ضرورة إضافة

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Server Component, use client` | `DOM SSR, Model, hydration` |
| `Server Action, use server, revalidatePath` | نقطة النهاية الموثقة |

## انقل الوظيفة

فصل تيار RSC، وعلامات إعادة التثبيت، والتحولات من UI. Save Server Actions إلى الخادم القديم API- نقل الصفحة إلى دولة محددة Wasm.

### شجرة الخادم والجزيرة العميلة

تحويل النموذج إلى الجمهور في HTML. وتنتمي أحداث العملاء إلى Wasm بعد التهوية، رمز الخادم يظل رمز الخادم.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Compare HTML without JS to the first values after Wasm launch.

[مرجع المثال](/ar/libraries/web/)

### الطماطم وحدود الخواديم

الإذن بالمغادرة و الطفرة في الخادم أعطى المصفح فقط العقد المسموح به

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

أرسل التسجيل بدون جلسة، ثم أكرر مع الرقم الحالي.

## تحقّق من النتيجة

تحقق من هويّة كوكيّة الهوية، ومؤسسة CSRF، وفشلت في العمل، وHTML/client على نفس المدخلات.

## ما يدعمه FFCrate

FFCrate SSR provides HTML and does not understand React Flight, Server Actions wire protocol, or ISR.

[توثيق FFCrate](/ar/guides/web/) · [المصدر الرئيسي](https://nextjs.org/docs/app/getting-started/server-and-client-components)
