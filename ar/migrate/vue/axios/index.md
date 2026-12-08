# Axios ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

109,527 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/axios/axios)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `axios.create, baseURL, params, timeout` | Port Htp, Request, Response |
| `axios.get<T>, AxiosError, validateStatus` | Resultito, Error ⁇ and explicit status check |
| `interceptors.request/response, refresh` | مكيّف وخدمة من نوع Htp |
| `AbortController, signal, CancelToken` | إلغاء النقل + طلب الهوية |
| `onDownloadProgress, responseType: blob` | ffcrate-transfer, staging and integrity check |

## انقل الوظيفة

توفير المعدات الأساسية، والتخلف، والإلغاء، ومكيفي الاستجابة.

### نسخ، URL، وراسمي

(ب) نقل الإطارات إلى المكيِّف، وكتابة قواعد التسلسل الاستعلامي والاستفسار، ويوفر نظام ffcrate-http أحذية ونطاقية، ويحتاج API تعسفياً إلى مكيِّف للنقل.

**Исходная интеграция**

```typescript
import axios from "axios";

const api = axios.create({
  baseURL: "https://orders.example/api",
  timeout: 8000,
  headers: { Accept: "application/json" },
});

export async function loadOrder(id: number, token: string, signal?: AbortSignal) {
  const { data } = await api.get<{ id: number; title: string }>("/orders/" + id, {
    headers: { Authorization: "Bearer " + token }, signal,
  });
  return data;
}
```

**API FFCrate для переноса**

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

Fill the URL with Unicode and space, comparison sequenceization on the client and test server.

### HTTP statuss and decoding

تحقق من عقد شركة ستاتوس المصدق عليها، وتزود شركة DTO بعد أن تفصلها، وتفصل بين فشل النقل وحالة شركة HTTP.

**التحقّق من التغييرات**

Expect separate results for 200, 404, 422, timeout, and broken JSON.

### المعترضون والتصوير والتجديد

إعداد رئيس قبل إرساله، 401 تجهيز بعد ذلك، تحديث المعلومات عن تحديث واحد فعال مع تكرار محدود.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**التحقّق من التغييرات**

Deliver two 401 responses at once and check one refresh.

[مرجع المثال](/ar/libraries/hooks/#api)

### إلغاء الاستجابات القديمة

أرسل إشارة الإلغاء المدعومة إلى النقل عندما تعيد الرد، تحديث النموذج فقط للهويات النشطة، بما في ذلك فرع الخطأ.

**Исходная интеграция**

```typescript
let current: AbortController | undefined;

export async function openOrder(id: number, token: string) {
  current?.abort();
  const controller = new AbortController();
  current = controller;
  const order = await loadOrder(id, token, controller.signal);
  if (current === controller) showOrder(order);
}
```

**API FFCrate для переноса**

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

غيّر الطلب وسلم الجواب السابق بعد الجواب الجديد

### استكمال التقدم ونشر الملفات

(د) السماح للمبادرة بالتوقيع من أجل التقدم على مفتاح التشغيل، والتحقق من حجم/مفصل الملف المرحل قبل استبداله، ومعالجة الرد الجزئي بصورة منفصلة.

**Исходная интеграция**

```typescript
const response = await api.get("/orders/1042/report.pdf", {
  responseType: "blob",
  onDownloadProgress: ({ loaded, total }) => renderProgress(loaded, total),
});
await publishReport(response.data);
```

**API FFCrate для переноса**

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

Interrupt the download, restore, then check that the old file is read before successful publication.

## تحقّق من النتيجة

Compare requests with Cookies and CORS, network error, abort and repeat after 401.

## ما يدعمه FFCrate

ffcrate-http ليس لديه شيء مشترك API بالنسبة للحوادث والمعترضين.

[توثيق FFCrate](/ar/api/#ffcrate-http) · [المصدر الرئيسي](https://axios-http.com/docs/intro)
