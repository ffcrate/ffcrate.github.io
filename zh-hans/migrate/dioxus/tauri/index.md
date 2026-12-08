# Tauri 命令 / WebView _ FFCrate

APIs 和标准需要适应器

113,498 GitHub ^ Tauri星等于2026-12-04. [指标来源](https://github.com/tauri-apps/tauri) (英语).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `invoke, command, tauri::State` | 清洁团队和服务处 |
| `WebviewWindow, capabilities` | `WindowSpec, ffcrate-webview, system Request` |

## 移植步骤

分离窗口、 引用、 来源和路径处理器。 将一个孤立的页面留给 WebView 系统, 并创建一个版本消息协议 。

### 团队类型和状态

保留一组狭窄的允许消息。 执行主机的Rust服务, 并在边界检查WebView序列化 。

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

拒绝任意有效载荷并定期执行.

### Web 窗口和系统接口

在 UI 主机中以现成的 Rust 树打开屏幕。 对于 WebView 的其余部分, 按来源配置权利和信件 。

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

请检查请求中是否有未知的操作和没有所需能力的窗口.

## 验证结果

检查被禁止的源代码, 未知命令, 并在您主动请求时关闭 WebView 。

## FFCrate 支持的功能

Tauri 能力和引用 ABI 并不是导入的. Windows 构建 WebView2 需要一个支持的系统环境.

[FFCrate 文档](/zh-hans/api/#ffcrate-webview) · [主要来源](https://v2.tauri.app/concept/architecture/)
