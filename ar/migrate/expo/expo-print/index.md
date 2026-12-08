# Expo Print ⁇ FFCrate

المكتبة؛ التغطية الجزئية

(133) 689 نانوغرام) - تنزيلات من البصمات المسروقة للفترة 2026-11-26 - 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-print)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `printAsync({ uri }), PDF` | `ffcrate-print::pdf, Source` |
| `printToFileAsync, html, margins` | إعداد قوات الدفاع الشعبي ونشرها على مراحل |

## انقل الوظيفة

Separate document generation, PDF preview andprint. For a finished PDF, open a system dialog, export HTML to PDF by separate server or platform.

### مطبوعة PDF ووثائق

نقل المصدر باعتباره مصدراً قابلاً للتحقق، والنظر في النتيجة على أنها استجابة منهجية.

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

**التحقّق من التغييرات**

تحقق لإلغاء نظام الهاتف و PDF مع صفحات متعددة.

### الناتج والملف المؤقت لنظام HTML

وفر نموذج طباعة HTML في مولد مناسب من مولدات PDF وقبل الطباعة، وفر الملف المؤقت والتحقق من سلامته.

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

**التحقّق من التغييرات**

Compare fields, page breaks, and offline image loading.

## تحقّق من النتيجة

تحقق من الـ (أ 4) والرسالة وحجم الميدان وإلغاء وفشل الطابعة المختارة.

## ما يدعمه FFCrate

لم يُدرج في برنامج &quot; بروزر &quot; (HTML) العالمي في إدارة PDF ffcrate-print.

[توثيق FFCrate](/ar/api/#ffcrate-print) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/print/)
