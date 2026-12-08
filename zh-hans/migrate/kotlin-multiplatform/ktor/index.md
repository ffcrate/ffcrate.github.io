# Ktor 客户端 — FFCrate

库 需要适配器

14,587 GitHub → Ktor 星等为2026-12-04. [指标来源](https://github.com/ktorio/ktor) 星等为1等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `HttpClient, defaultRequest, ContentNegotiation` | HTTP 端口和 DTO 编码c |
| `HttpRequestRetry, suspend, cancel` | 请求ID、 重试处理和取消 |

## 移植步骤

保存请求/ 响应合同、 引擎、 内容谈判、 认证和取消。 文件需要使用 ffcrate-transfer 。 对于 API , 将网络适配器移植到合同中, 或者将 Ktor 留在 KMP 之外 。

### Http 客户端和插件

设置 Content- Type、 页眉和适配器的超时逻辑。 将请求和回复的客户端编码符分开移动 。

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

检查无效的JSON,403和已安装头条.

### 衣冠、重试和队列

以失败的方法和理由来重复的规则除外, 特别是记录。 过时的回复不应取代视图 。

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

重复超时并检查无双突变.

## 验证结果

请检查access-date=中的日期值 (帮助) 输入的远程响应, CORS, cookie, 401后重试和超时.

## FFCrate 支持的功能

在ffcrate-http中,没有常见的等效插件管道和WebSocket API.

[FFCrate 文档](/zh-hans/api/#ffcrate-http) · [主要来源](https://ktor.io/docs/client-create-new-application.html)
