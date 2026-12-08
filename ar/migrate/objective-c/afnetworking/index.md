# AFNetworking ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

33,311 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/AFNetworking/AFNetworking)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `AFHTTPSessionManager, AFJSONResponseSerializer` | ميناء شركة HTTP ونتيجة الطرود |
| `downloadTask, NSProgress, cancel` | FFCrate Transfer, Staging, Identity |

## انقل الوظيفة

إنقاذ عقود الإمتياز والرد على التسلسل بينما تنقل الشاشة وتأخذ الوقت وتكرر وأخطاء الخدمة ffcrate-transfer لتحميل كبير.

### مدير الجلسة والتسلسل

حركوا قاعدة "القاعدة" وقواعد التسلسل، وتشاركوا المركزات والأخطاء في العميل Rust الوظائف.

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

Compare 200, 404 and incompatible Content-Type.

### الإلغاء والتقدم والملفات

ابقوا التقدم منفصلاً عن الطريق النهائي تفقدوا البيانات قبل نشرها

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

Cancel the download at 50% and check that the old file is intact.

## تحقّق من النتيجة

مقارنة بإلغاء طلب عندما يكون المراقب مغلقاً ويعيد تشغيله بملف معبأ جزئياً

## ما يدعمه FFCrate

ويتم حفظ المشروع، وعند هجرة منطق النقل، التركيز على النظام المدعوم الملزم.

[توثيق FFCrate](/ar/api/#ffcrate-http) · [المصدر الرئيسي](https://github.com/AFNetworking/AFNetworking)
