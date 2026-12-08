# URL 会议_FFCrate

API 和标准 —— 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `URLSession.data(for:), URLRequest` | HTTP 端口和结果 |
| `background session, downloadTask, resumeData` | ffcrate-transfer 、 装配和日记 |

## 移植步骤

将 URLSession 配置、 代表及背景会话ID 保存为 Apple 主机的一部分。 对于应用程序, 流到 ffcrate-transfer, 将服务器请求留给专用适配器 。

### 任务、 URL 请求和 HTTP 状态

采取超时和委托处理方式退出UI. 通用方法除合同后本土运输外.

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

比较重定向, 304, 和网络错误 。

### 文件、 ETags 和回收

要在暂停后下载, 请使用支持 OS 后端。 在转移所有权前保存检查点, 在检查后公布文件 。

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

停止应用程序,并在返回后检查结果.

## 验证结果

检查暂停后的工作, 代表重新交付时重新启动, 对新的ETag 的反应。

## FFCrate 支持的功能

FFCrate覆盖下载脚本. HTTP cookie/auth和自定义会话代表器存储在桥后.

[FFCrate 文档](/zh-hans/api/#ffcrate-transfer) · [主要来源](https://developer.apple.com/documentation/foundation/urlsession)
