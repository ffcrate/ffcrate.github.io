# Alamomafire — FFCrate (法语).

库 需要适配器

42,396 GitHub 星等为2026-12-04. [指标来源](https://github.com/Alamofire/Alamofire) 星等为2,396等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `AF.request, validate, responseDecodable` | HTTP 端口和状态验证 |
| `RequestInterceptor, RetryPolicy, cancel` | 明确的重复和身份识别政策 |

## 移植步骤

将请求构建器,响应验证,重试和令牌适配器移动到 HTTP 服务接口中。对于可核查的下载,请使用ffcrate-transfer,将取消与所有者连接起来.

### 请求、审定和解码

识别您编码参数、 标题、 JSON DSO 和状态行为的方式。 对于存储的 Apple 传输, 制作一个狭义的适配器 。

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

检查201,401和被击伤的身体.

### 拦截器、适配器和取消

从重试中分离授权 。 取消请求并保护模型不被晚期事件影响 。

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

在更新令牌时打开另一个命令.

## 验证结果

请检查access-date=中的日期值 (帮助) 401/429代码,两个平行刷新操作,进度,以及过时的回调.

## FFCrate 支持的功能

拦截器和序列化请求仍然是应用程序API或Apple Bundle.

[FFCrate 文档](/zh-hans/api/#ffcrate-http) · [主要来源](https://alamofire.github.io/Alamofire/)
