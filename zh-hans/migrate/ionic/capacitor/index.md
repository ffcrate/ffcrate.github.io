# 电容器 FFCrate

UI- tulkit → 需要一个适配器

17,215颗GitHub恒星,位于2026-12-04. [指标来源](https://github.com/ionic-team/capacitor).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `registerPlugin, Plugins, requestPermissions` | OS模块, 请求/回复 |
| `addListener, capacitor.config, deep links` | `BuildProperties, host lifecycle, DeepLinks` |

## 移植步骤

拆卸用于权限、通知、文件和系统能力的插件。对于每个插件,请选择 FFCrate 软件包或严格输入的本地边框,并配置主机宣言。

### 插件、请求和权限

对于每个插件,迁移方法,需要权限,以及不执行的行为.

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

在所支持的设备和Web上调用方法.

### 配置、活动和事件

将订阅连接到窗口或进程, 以及由此产生的事件连接到域名命令。 请检查冷启动深链接 。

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

冷暖的开始时发送一个消息.

## 验证结果

重放许可被拒绝,能力不足,回归前缘和历史深层链接.

## FFCrate 支持的功能

电容插件和WebView桥不运行于FFCrate.

[FFCrate 文档](/zh-hans/api/#ffcrate-system) · [主要来源](https://capacitorjs.com/docs)
