# Alamofire ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

42,396 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/Alamofire/Alamofire)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `AF.request, validate, responseDecodable` | ميناء شركة HTTP والتحقق من الوضع |
| `RequestInterceptor, RetryPolicy, cancel` | سياسة التكرار والهوية الصريحة |

## انقل الوظيفة

نقل بناة الطلب، والتحقق من صحة الاستجابة، والإعادة إلى العمل، والمكيّف المكسور إلى واجهة الخدمات الخاصة بشركة HTTP، ولعمليات التنزيل التي يمكن التحقق منها، استخدام محطة ffcrate-transfer التي تربط الإلغاء بالمالك.

### الطلبات والمصادقة عليها وترميزها

حددي الطريقة التي تزينين بها البارامترات، والرؤساء، و(جون دي تي) وسلوك الوضع، لنقل (آبل) المخزنة، تجعلين مكيفا ضيقا.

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

تحقق 201، 401 والجسم المضرب.

### المعترضون والمكيفون والإلغاء

الحصول على إذن منفصل من إعادة النظر، ويتم التحقق بشكل منفصل من طلب إلغاء النموذج وحماية النموذج من حدث متأخر.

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

فتح نظاما آخر وقت استكمال الضجة.

## تحقّق من النتيجة

تحقق من 401/429 شفرة، واثنين من عمليات التجديد المتوازية، والتقدم، وبقايا الاسترجاع.

## ما يدعمه FFCrate

ولا تزال طلبات الاعتراض والتسلسل هي الطلب المقدم من API أو آبل بوندل.

[توثيق FFCrate](/ar/api/#ffcrate-http) · [المصدر الرئيسي](https://alamofire.github.io/Alamofire/)
