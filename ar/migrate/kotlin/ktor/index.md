# Ktor Client ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

§ 587 14 غيت هوب نجوم الكرت في 2026-12-04. [مصدر المؤشر](https://github.com/ktorio/ktor)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `HttpClient, defaultRequest, ContentNegotiation` | ميناء HTTP ورمز DTO(ج) |
| `HttpRequestRetry, suspend, cancel` | تحديد هوية الطلب، وتجهيز إعادة التأهيل، والإلغاء |

## انقل الوظيفة

(د) توفير طلب/استجابة، ومحرك، ومفاوضة، وفترة، وإلغاء، فيما يتعلق بالملفات، استخدام ffcrate-transfer.

### HtpClient and Plugins

(ب) تحديد منطق (كونت تايب) والرؤس والتوقيت مع المكيف، ونقل رمز الطلبات والاستجابات إلى العملاء بشكل منفصل.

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

تحقق من غير صحيح JSON، 403 وركبت الرأس.

### Coroutines, retry and queue

ولا ينبغي أن يحل رد الفعل العتيق محل الرأي.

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

إعادة التأريخ والتأكد من عدم ازدواجية الطفرة.

## تحقّق من النتيجة

تحققي من المستجيبات المطبعية، و مُعدّة الكوكيز، و الاستعادة بعد 401 وتوقيت المغادرة.

## ما يدعمه FFCrate

لا يوجد ما يعادل خط أنابيب البلوجين وشبكة ويب سوكيت API في ffcrate-http.

[توثيق FFCrate](/ar/api/#ffcrate-http) · [المصدر الرئيسي](https://ktor.io/docs/client-create-new-application.html)
