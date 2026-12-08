# URLSession ⁇ FFCrate

مؤشرات الأداء والمعايير؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `URLSession.data(for:), URLRequest` | HTTP port and Result |
| `background session, downloadTask, resumeData` | ffcrate-transfer, staging and journal |

## انقل الوظيفة

وفّر تشكيلة الامتيازات، ودورة المندوبين والخلفية، التي تم تحديدها كجزء من مضيف آبل. ffcrate-transferأترك طلبات الخادم إلى مكيف مخلص

### المهمة، والبعثة الأوروبية للإغاثة، ومركزي الشرطة التابعين لها

خذ الوقت و تجهيز المندوبين خارج وحدة التفتيش المشتركة من أجل أساليب عامة، وإنقاذ النقل المحلي من وراء العقد.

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

Compare redirect, 304, and network error.

### الملفات والهاتف والانتعاش

للتنزيل بعد التعليق، استخدام الدعم المقدم من مكتب خدمات الرقابة الداخلية وإنقاذ نقطة التفتيش قبل نقل الملكية، ونشر الملف بعد التحقق منه.

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**التحقّق من التغييرات**

أوقف الطلب وتحقق من النتيجة بعد إعادتها.

## تحقّق من النتيجة

تحقق من العمل بعد التقاعد، مندوب إعادة التسلم عندما يُعاد تعيينه، ورد الفعل على التاج الجديد.

## ما يدعمه FFCrate

FFCrate ويغطي نص التنزيل، ويخزن المندوبون في الدورة التخصصية والعرفية للشركة خلف الجسر.

[توثيق FFCrate](/ar/api/#ffcrate-transfer) · [المصدر الرئيسي](https://developer.apple.com/documentation/foundation/urlsession)
