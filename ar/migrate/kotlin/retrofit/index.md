# Retrofit / OkHtp ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

43,945 GitHub · Retrofit stars at 2026-12-04. [مصدر المؤشر](https://github.com/lysine-dev/retrofit)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@GET, @Path, Converter, OkHttp Interceptor` | ميناء شركة HTTP، DTO، ومسؤولون عامون |
| `Call.cancel, enqueue, retryOnConnectionFailure` | مكيِّف الإلغاءات وهوية الإطلاق |

## انقل الوظيفة

انقذوا عقود طرق مشروحة، حقول لا يمكن إبطالها، التسلسل، رموز الأخطاء Rust الواجهة وترك النقل إلى المضيف المكون حتى API يجري تنفيذها.

### التوقيعات والمبعوثين والمعترضين

وضع بارامترات للمسارات، ونوع الاستجابة، والرأس في وظيفة Rust، وترك محولات تجهيز الجثث عند الحدود.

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

Compare bind parameter, status, and decoding error.

### إلغاء، تكرار واتصال خاطئ

لا تغير سلوك الطفرة خلال الوقت، اغلق المفتاح النشط، وأعيد فحص الرد المتأخر.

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

Simulate timeout with repeat GET and abolish before response.

## تحقّق من النتيجة

مقارنة بين الدعوة إلى التقديم، والإعادة من جديد، وتعدد الجوانب، وتوقيت الاستجابة، والإلغاء عند الملاحة.

## ما يدعمه FFCrate

ولم تدرج بعد في الوثيقة ffcrate-http مؤشرات واعتراضات كاملة شبيهة بمخططات مبادرة HTTP.

[توثيق FFCrate](/ar/api/#ffcrate-http) · [المصدر الرئيسي](https://github.com/square/retrofit)
