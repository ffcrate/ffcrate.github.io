# Tauri 对话框 — FFCrate

· 部分报道

1,595,452 npm ^ @tauri-apps/plugin-dialog 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-dialog) (中文(简体) ).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `open, filters, directory` | ffcrate-pickers 和输入请求 |
| `save, ask, confirm` | 系统拾取器, 对话框, 已安装文件 |

## 移植步骤

匹配打开/ 保存、 文档类型、 多重选择以及标准文件夹的来源。 通过输入结果将生成的文件链接到场景 。

### 选择要打开的文件

指定 OS 选择的资源类型和过滤器。将取消的结果与无法使用的函数分开处理。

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

检查主机上选择,取消和无法获得采摘者.

### 养护和确认

保存一个明确的名称、 扩展名检查和替换请求。 已根据 OS 规则进行校验的内容 。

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

检查拒绝覆盖并保存到无法访问的文件夹中 。

## 验证结果

检查取消,选择多个文件,并在明确选择路径后进行记录.

## FFCrate 支持的功能

文件访问和系统权限取决于平台.

[FFCrate 文档](/zh-hans/api/#ffcrate-pickers) · [主要来源](https://v2.tauri.app/plugin/dialog/)
