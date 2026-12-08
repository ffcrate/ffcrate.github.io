# Dio ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

12,844 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/cfug/dio)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Dio, BaseOptions, Interceptors` | HTTP Port and Rust Middleware Policy |
| `CancelToken, onReceiveProgress` | إلغاء النقل والهوية والأحداث المرحلية |

## انقل الوظيفة

(ج) سياسات الأذون، والتوقيت، والإعادة، والاعتراضات، والإلغاء فيما يتعلق بالطلبات المشتركة للمهندسين المعنويين، وبالنسبة للملفات الأكبر، استخدموا ffcrate-transfer مع التحقق من صحة SHA-256.

### المعاينات والرؤوس والمعترضات

(ب) وضع القاعدة (URL) ورأسها (uth) في مكيف العملاء، وتجهيز الوضع في (Result)، والتأكيد على طريقة ودعم رئيسي لكل مضيف.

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

Compare 2x, timeout and 401 with fixed transport.

### وقف العمل والتقدم

ويلغي هذا النموذج، حيثما أمكن ذلك، ويتحقق بشكل منفصل من الهوية بحيث لا يستكمل الرد المتأخر أي أمر آخر.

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

توقف عن التحميل عند المغادرة وتلقي رد متأخر

## تحقّق من النتيجة

اديروا المستجدات مرة واحدة بالضبط، وقت مستقطع، تكرار الطلب، تغيير الشبكة وإلغاء النقل.

## ما يدعمه FFCrate

الحالي ffcrate-http وتركز على عمليات تنزيل نظام نقل الأسلحة البشرية والمحاكمة المحدودة، ولا يوجد برنامج هام للتنقل بين البلدان النامية. API مع خط الأنابيب المعترض

[توثيق FFCrate](/ar/api/#ffcrate-http) · [المصدر الرئيسي](https://pub.dev/packages/dio)
