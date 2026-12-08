# Dio – FFCrate (英语:FDOC0X).

库 需要适配器

12,844 GitHub星等为2026-12-04. [指标来源](https://github.com/cfug/dio).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Dio, BaseOptions, Interceptors` | HTTP 端口和 Rust 中间软件政策 |
| `CancelToken, onReceiveProgress` | 取消运输、身份证和进度活动 |

## 移植步骤

为共享的 HttpClient 应用程序保存授权政策, 超时, 重试, 截取和取消。 对于更大的文件, 请使用 SHA-256 验证的 ffcrate-transfer 。

### 基准选项、信头和拦截器

将基础 URL 和 认证 头 放到客户端适配器中, 状态处理到结果中, 并且确认每个主机的方法和头支持 。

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

比较 2xx,超时和401与固定运输.

### 取消调试和进度

在可能的情况下取消IO. 该模型单独检查ID,这样延迟响应不会更新另一个订单.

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

离开时停止下载,并发送延迟回复.

## 验证结果

运行刷新代号精确一次,超时,重复请求,更改网络并取消传输.

## FFCrate 支持的功能

目前的ffcrate-http专注于HTTPS的下载和有限的试验. 没有完整的HTTP API带有截流管.

[FFCrate 文档](/zh-hans/api/#ffcrate-http) · [主要来源](https://pub.dev/packages/dio)
