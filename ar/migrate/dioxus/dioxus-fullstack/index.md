# Dioxus Fullstack ⁇ FFCrate

APIs and Standards Need a Adapter

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `#[server], server context, fullstack` | صنفت ميناء وخدمة شركة HTTP |
| `SSR, hydration, server_cached` | DOM SSR and Initial Model |

## انقل الوظيفة

(د) مهام خادم الإجازات (Rust) على حدة، وتصديرها من خلال نظام &quot; URL &quot; و &quot; DTO &quot; المعتاد، وجمع &quot; SSR FFCrate &quot; بنفس الحمولة، وبناء الشيكات، والامتثال لمركز العملاء.

### وظائف الموظفين وقسم الشؤون الإنسانية

حرّكوا الـ(يورل) وعقود الجسد، ووفروا الإذن وتجهّز الوضع، وواجهة واحدة تسمح لكِ باستخدام مُتكيفين مختلفين من (إس إس إس إس إس إس إس إس إس إس إس إن إس) والزبون.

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

تحقق من عدم وجود جلسة وعدم توافر الخادم.

### HTML, hydration and data

اختاروا صورة أولية عامة ومفاتيح ثابتة، وقطعوا على الخادم، والحد من منطقة الاستفسارات أو تأمين المحتوى المشترك.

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

Compare HTML, hydration, and two different sessions.

[مرجع المثال](/ar/libraries/web/)

## تحقّق من النتيجة

تحقق من البسكويت و 401 إعادة التواصل و إفتتاح الغسيل و التنظيف المباشر

## ما يدعمه FFCrate

The server_ven mechanism, automatic chainization and Dioxus server hooks are not imported.

[توثيق FFCrate](/ar/guides/web/) · [المصدر الرئيسي](https://dioxuslabs.com/learn/0.7/essentials/fullstack/)
