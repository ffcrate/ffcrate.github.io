# 反转 / OkHttp → FFCrate

库 需要适配器

43,945 GitHub → 2026-12-04. [指标来源](https://github.com/lysine-dev/retrofit) 逆变星等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@GET, @Path, Converter, OkHttp Interceptor` | HTTP 端口、 DTO 和一般信头 |
| `Call.cancel, enqueue, retryOnConnectionFailure` | 取消适配器并启动 ID |

## 移植步骤

保存附加注释的方法合同,无效字段,序列化,以及错误代码。将调用转换到寄存器的 Rust 接口,然后将传输留给已配置的主机,直到 API 执行为止.

### 签署、转换器和拦截器

将路径参数,响应类型和信头设置到Rust函数中. 将身体处理转换器留在边框.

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

比较绑定参数,状态,以及解码错误.

### 取消、 重复和错误调用

在超时时不要改变突变行为。 取消活动键, 并重新检查后期响应 。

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

模拟超时, 重复获取, 并在回复前取消 。

## 验证结果

将调用比对为认证, 刷新符号, 多部分, 响应超时, 以及导航时取消 。

## FFCrate 支持的功能

完全的Retrofit类似HTTP API和拦截器尚未包含在ffcrate-http中.

[FFCrate 文档](/zh-hans/api/#ffcrate-http) · [主要来源](https://github.com/square/retrofit)
