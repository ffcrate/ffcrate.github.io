# منبر فيرسيل ⁇ FFCrate

الخدمات: تحتاج إلى مكيّف

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `vercel.json, rewrites, output` | القواعد القانونية للصادرات والهاتف |
| `Serverless Functions, Edge, env` | نقطة نهاية الخدمة وتشكيلها |

## انقل الوظيفة

تحديد الوقت المحدد/المعرّض للرؤساء، وإعادة توجيه الأصول العامة ومساراتها، ويمكن استضافة التصدير الثابت على أساس الاستضافة الثابتة، وتدير شركة SSR خدمتكم بنفس طراز URL.

### الرهائن والإحصاء وإعادة التوجيه

وفّر الطريق الكانوني وأعيد كتابة موقع المعالج الخاص بوكالة الفضاء الخاصة حيث يمكنها تنفيذ مضيف الطلب.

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

افتح طريقاً عميقاً بدون انتقال سابق

[مرجع المثال](/ar/libraries/web/)

### وظائف الموظفين والأسرار

إتركْ التكوينَ الخادمَ فقط في وقتِ الجري والفحص API تُثيرُ بغض النظر عن UI.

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

تحقق من الطلب البارد وتأكد من عدم وجود أسرار في صادرات العملاء.

## تحقّق من النتيجة

تحقق من إعادة كتابة التصفيق، وصحح خطة وحدة المياه والصرف الصحي، وضبط الماشية، وفصل الشبكات، ووصلات مباشرة.

## ما يدعمه FFCrate

عدد ساعات العمل المحددة في السجلات الخاصة/الدرجات API ويظل المعهد في المساندات الحالية.

[توثيق FFCrate](/ar/guides/web/) · [المصدر الرئيسي](https://vercel.com/docs)
