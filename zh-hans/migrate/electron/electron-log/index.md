# 电子记录 → FFCrate

· 部分报道

2026-12-04. 1,478颗吉特胡布星. [指标来源](https://github.com/megahertz/electron-log).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `log.transports.file, log.level` | 地方日报和集会身份证 |
| `main/renderer logs, scope` | 主机诊断和输入导出 |

## 移植步骤

写下渲染器/ 主上下文、 文件级别和旋转。 将生命周期事件移动到 Journal , 并留下一个用户可读的诊断命令 。

### 记录、级别和版本

将分类和字段减少为结构化事件。 将明确字段组合起来, 将日记与字符连接起来 。

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**检查修改**

比较新录制,重启和文物版.

### 报告的收集和输出

在日志中存储窗口和处理标记,在字段过滤后将卸载发送到明确的命令.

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

从两个窗口检查本地报告并隐藏敏感字段.

## 验证结果

请检查access-date=中的日期值 (帮助) 事故发生后的最新事件保存情况以及输出字段内没有秘密.

## FFCrate 支持的功能

聚合服务器和应用程序记录背景仍然是应用程序的一部分。

[FFCrate 文档](/zh-hans/api/#ffcrate-diagnostics) · [主要来源](https://github.com/megahertz/electron-log)
