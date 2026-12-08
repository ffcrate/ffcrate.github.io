# AFNetworking — FFCrate 互联网档案馆的存檔,存档日期2013-09-02.

库 需要适配器

33,311 GitHub 星等为2026-12-04. [指标来源](https://github.com/AFNetworking/AFNetworking).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `AFHTTPSessionManager, AFJSONResponseSerializer` | HTTP 端口和剖析结果 |
| `downloadTask, NSProgress, cancel` | FFCrate 传输、设置、身份 |

## 移植步骤

在移动屏幕时保存NSURLSession合同和响应序列化,将时间取出,重复和错误到服务,连接ffcrate-transfer进行大下载.

### 会话管理器和序列化

在客户端的Rust功能中移动碱基URL和序列化规则,共享状态和错误.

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

比较 200, 404和不兼容的内容-Type.

### 取消、 进度和文件

将进度与最终路径分开。 在发布前检查数据, 取消时清晰显示您的策略 。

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

以 50% 取消下载, 并检查旧文件是否完整 。

## 验证结果

比较在控制器关闭时取消一个请求,然后以部分下载的文件重启它.

## FFCrate 支持的功能

工程已存档。 迁移运输逻辑时, 将焦点放在所支持的系统绑定上 。

[FFCrate 文档](/zh-hans/api/#ffcrate-http) · [主要来源](https://github.com/AFNetworking/AFNetworking)
