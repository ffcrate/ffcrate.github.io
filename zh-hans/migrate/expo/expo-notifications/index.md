# Expo 通知 — FFCrate

· 部分报道

10,185,132 npm ^ 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-notifications)的expo-nocation下载.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `requestPermissionsAsync, Android channels` | ffcrate-notifications, 主机权限 |
| `notification response, data.url` | 深链接和已验证信件 |

## 移植步骤

匹配本地通知、 订阅、 动作类别和有效载荷的路径 。 对于远程发送, 请选择每个主机的导线, 并更新服务器上的符号 。

### 许可证和渠道

将频道,权限,以及选择退出处理链接到特定的OS. 请检查宣言的平台条目.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**检查修改**

在清理设置上,拒绝解析,然后检查重复.

### 开通通知和有效载荷

将有效载荷转换为域动作 。 在应用程序和冷启动时处理一次之前检查设置 。

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**检查修改**

重送同一事件,并检查是否没有重复.

## 验证结果

检查解析度, 令牌更新, 在冷启动后单击并压制双倍 。

## FFCrate 支持的功能

Expo Push Service及其收件API不属于FFCrate SDK. APN和Web Push需要服务器配置.

[FFCrate 文档](/zh-hans/api/#ffcrate-notifications) · [主要来源](https://docs.expo.dev/versions/latest/sdk/notifications/)
