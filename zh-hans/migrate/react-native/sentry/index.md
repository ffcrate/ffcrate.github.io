# 哨兵 FFCrate

· 部分报道

1,828 GitHub → 2026-12-04. [指标来源](https://github.com/getsentry/sentry-react-native) 为回射原生恒星而哨兵.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `breadcrumbs, release, environment` | 期刊、组件元数据和导出边界 |
| `captureException, beforeSend, symbolication` | 本地报告、过滤和导出边框 |

## 移植步骤

将面包屑和ID 传输到您的本地日报, 允许为想要的平台事件收费。 导出和服务器符号化在产品边界连接 。

### 活动、杂志和版本

按照版本定义本地事件图和符号化方法,将汇总和通知与所选服务合并.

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

确保新版本的纪录与所期望的构建相匹配.

### 错误、隐私和卸载

保存事件类型、 状态和可用的构建链接。 在记录和发送之前先过滤值。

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

创建测试故障,在重启后拾取报告,并比较迷彩字段.

## 验证结果

在测试过程中记录掉落,检查日志的恢复情况,并匹配构建版本的符号.

## FFCrate 支持的功能

FFCrate有本地诊断,聚合,符号化,服务之间的追踪仍然是外部轮廓.

[FFCrate 文档](/zh-hans/api/#ffcrate-diagnostics) · [主要来源](https://docs.sentry.io/platforms/react-native/)
