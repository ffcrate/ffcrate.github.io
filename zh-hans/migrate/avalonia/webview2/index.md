# 微软边缘WebView2 → FFCrate

SDK 需要适配器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `CoreWebView2, Source, NavigationStarting` | `ffcrate-webview, allowlist origin` |
| `WebMessageReceived, PostWebMessageAsJson` | WebView 桥和键入的有效载荷 |

## 移植步骤

将 FFI 传输到 WebView2, 来源, 注入脚本, 以及消息计划到应用程序 schema 层。 当嵌入 FFCrate 时, 启用适当的平台功能 。

### 内建页面和来源

检查 WebView2 配置和 Windows 上的运行时间可用性 。 在标签中单独指定有效的地址 。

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

比较允许的地址,未知方向,以及缺少组件.

### 信件和本地团队

在解码前保存消息的源码。 将未知请求中的失败添加到输入的动作集中 。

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

拒绝来自他人的事件发生,并向UI发送工作人员回复.

## 验证结果

检查新的用户配置文件, 允许列表 URL, 跨源帖, 并处理不运行时间 。

## FFCrate 支持的功能

WebView2在Windows上使用系统环境,一个完整的浏览器不包含在FFCrate二进制中.

[FFCrate 文档](/zh-hans/api/#ffcrate-webview) · [主要来源](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)
