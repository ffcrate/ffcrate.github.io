# Freezed ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

198 2 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/rrousselGit/freezed)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@freezed, union, copyWith` | `Rust struct, enum, pattern matching` |
| `fromJson, toJson, unionKey` | DTO and Versionized Analysis |

## انقل الوظيفة

Compare union variants with Rust enum, value objects with struct. Define Clone/PartialEq and the chainization scheme separately from UI.

### السجلات والنقابات والنسخ

○ خيارات السطو أو العمل، ومجالات المساواة - أنواع واضحة من Rust - مع الاستعاضة عن السجل الهيكلي المرغوب فيه.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**التحقّق من التغييرات**

تحقق من جميع فروع القديمة عندما/map على التركيبات.

### التسلسل والتوافق

احفظوا أسماء الأسلاك و قيم النسيج و حقول تاريخية لا يمكن إبطالها أدخلوا نسخة التصدير عندما تغيرون الخطة

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**التحقّق من التغييرات**

Decode the old payload, the unfamiliar option, and the missing value.

## تحقّق من النتيجة

تحققي من جولة اختبارات المطابقة الحالية لـ (الجوسون) وعلامة مجهولة وبطلانها وتغيّر اختبارات المطابقة

## ما يدعمه FFCrate

مولد دارت واتفاقية جوسون لا تعمل داخل كارجو.

[توثيق FFCrate](/ar/guides/project-structure/) · [المصدر الرئيسي](https://pub.dev/packages/freezed)
