# 轴心国 ⁇ FFCrate

库 需要适配器

109,527 GitHub星等为2026-12-04. [指标来源](https://github.com/axios/axios).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `axios.create, baseURL, params, timeout` | Http 端口、 请求、 响应 |
| `axios.get<T>, AxiosError, validateStatus` | 结果<Dto, 错误> 和明确状态检查 |
| `interceptors.request/response, refresh` | Http 适配器和打字服务 |
| `AbortController, signal, CancelToken` | 取消运输 + ID 请求 |
| `onDownloadProgress, responseType: blob` | ffcrate-transfer, 装配和完整性检查 |

## 移植步骤

保存基础 URL,默认,取消,以及响应适配器. 分离基于浏览器的 HTTP 和文件下载,从场景中分别定义 DTO 和错误政策.

### 复制、 URL 和信头

将实例设置转移到适配器。 写入查询序列化规则和基准 URL。 ffcrate-http 提供系统启动和范围, 任意的 API 需要传输适配器 。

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

**检查修改**

将URL填充Unicode和空间,比较客户端的序列化和测试服务器.

### HTTP 状态和解码

检查验证状态合同, 在解码字节后提供 DTO 。 区分运输失败和 HTTP 状态 。

**检查修改**

期待200,404,422分机的分机结果,超时,并破损的JSON.

### 拦截器、认证和重复

发送前设置信头准备, 401 处理后。 在一次活动更新上更新符号, 重复次数有限 。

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

**检查修改**

一次发送2个401个回复并检查1个刷新.

[示例参考](/zh-hans/libraries/hooks/#api)

### 取消和逾期答复

将支持的取消信号发送到传输中。返回响应时,只更新当前ID的模型,包括错误分支。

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

**检查修改**

更改顺序,并在新单后交付之前的答案.

### 上传进度和文件发布

让 UI 签名以获取操作密钥的进度。 在被替换前检查已显示文件的大小/ 小时, 并分别处理部分响应 。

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

**检查修改**

中断下载,恢复,然后在成功发布前检查旧文件是否被读取.

## 验证结果

与 cookie 和 CORS 比较请求,网络错误,在 401 之后中止和重复 。

## FFCrate 支持的功能

ffcrate-http对于Axios实例和拦截器没有常见的API.

[FFCrate 文档](/zh-hans/api/#ffcrate-http) · [主要来源](https://axios-http.com/docs/intro)
