# Expo FileSystem FFCrate

المكتبة؛ التغطية الجزئية

652 230 17 نانوغرام من الكيلوغرامات من المواد المسيلة للنظم الوسيطة من أجل 2026-11-26 - 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-file-system)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `File, Directory, Paths` | ffcrate-files, directory type and staged write |
| `downloadFileAsync, DownloadResumable` | ffcrate-transfer, HTTP Range, log |

## انقل الوظيفة

(و) أن تقطع ffcrate-files على المسارات، و ffcrate-blob للقطع، و ffcrate-transfer للحجز، وفي كل مكتب من مؤسسات العمليات، تقسم الواردات الخاصة، والمخبأة، والمشتركة، وصادرات الأوراق المالية.

### مسارات وسجلات File/FileSystem

وثائق منفصلة وملفات مخبأة ومؤقتة - وفر التعبئة في دليل المقصد حتى يعمل المنشور الذري في نظام الملفات.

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

Simulate the validation error and make sure the final file has not changed.

### التحميل والتوقف والاستئناف

احفظ هويّة الأحذية وتحقق من (تيج) و(رانج) قبل الرصيف لا تتصل بقطع النقل عند بناء وحدة النقل

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**التحقّق من التغييرات**

Restart in the middle of the download and check the final hash.

## تحقّق من النتيجة

(ج) الإلغاء المتحقق، والمصادقة على المخبأ، وقسم الصحة العامة -256، واستئنافها بعد إعادة التشغيل، ونظام الاختبارات الموحّد.

## ما يدعمه FFCrate

ويستخدم شبكة الإنترنت نموذجاً للمصفوفين وينقذ عمليات التنزيل، وتتصرف المسارات المحلية وأجهزة المسح الضوئي التابعة للقوات المسلحة السودانية بطريقة مختلفة.

[توثيق FFCrate](/ar/api/#ffcrate-files) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/filesystem/)
