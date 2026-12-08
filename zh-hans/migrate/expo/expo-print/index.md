# Expo Print – FFCrate (英语).

· 部分报道

1,333,689 npm ^ 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-print) Expo-print下载.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `printAsync({ uri }), PDF` | `ffcrate-print::pdf, Source` |
| `printToFileAsync, html, margins` | 准备PDF和分阶段出版 |

## 移植步骤

单独的文档生成、 PDF 预览和打印。对于完成的 PDF ,打开系统对话框,通过单独的服务器或平台导出 HTML 到 PDF 。

### 打印 PDF 文档

将源作为可核查源转移,并将结果视为系统反应。

`print.rs`

```rust
#[cfg(feature = "document-services")]
use ffcrate::{
    print,
    system::{Reply, Request, Source, Status},
};

#[cfg(feature = "document-services")]
fn print_order(path: &str) -> Option<Request> {
    let document = Source::new(path)?;
    Some(print::pdf(52, &document, "Orders"))
}

#[cfg(feature = "document-services")]
fn print_result(reply: &Reply) -> &'static str {
    match reply.status {
        Status::Ready => "Print request accepted",
        Status::Cancelled => "Cancelled",
        _ => "Printing unavailable",
    }
}

#[cfg(feature = "document-services")]
fn print_command(path: &str) -> Option<ffcrate::WindowCommand> {
    Some(print_order(path)?.into())
}
```

**检查修改**

检查可取消系统对话框和多页的PDF.

### HTML 输出和临时文件

将 HTML 打印模板保存在一个合适的 PDF 生成器中。在打印前,保存临时文件并检查其完整性。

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

比较字段,分页符,以及离线图像加载.

## 验证结果

请检查所选打印机的 A4 和 字母、字段大小、 取消和失败 。

## FFCrate 支持的功能

PDF中通用的HTML浏览器布局不包含在ffcrate-print中.

[FFCrate 文档](/zh-hans/api/#ffcrate-print) · [主要来源](https://docs.expo.dev/versions/latest/sdk/print/)
