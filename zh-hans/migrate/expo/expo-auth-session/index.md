# —— FFCrate 展览会

图书馆 · 可移动

2,826,838 npm ^ 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-auth-session)的expo-auth-session下载.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `useAuthRequest, makeRedirectUri` | Sessions::begin, 客户端, 注册的 URL |
| `promptAsync result, code verifier, redirect` | `Sessions::complete, Completion, exchange_form` |

## 移植步骤

在现有的后端匹配调用和代码交换,配置重定向URI,PKCE和ffcrate-auth-session中的状态,注册深链接和持续的一发返回.

### 请求设置和浏览器

将重定向 URI 和 OAuth 客户端分别设置为平台。 将浏览器会话运行为系统能力 。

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

检查目标主机上的URL并取消用户登录.

### 状态、PKCE和冷返回

请检查初始会话和寿命, 将代码分开交换, 并保存已处理过的回调 。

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

重复回调,比较错误的状态和生命的过期时间.

## 验证结果

检查取消, 状态不正确, 重新启动后重复调用, 并纠正浏览器的路由 。

## FFCrate 支持的功能

提供方和交换代号的代号仍由申请合同规定。

[FFCrate 文档](/zh-hans/api/#ffcrate-auth-session) · [主要来源](https://docs.expo.dev/versions/latest/sdk/auth-session/)
