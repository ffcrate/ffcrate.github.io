# جاكسون FFCrate

المكتبة: تحتاج إلى مكيّف

378 2 غيت هوب جاكسون النجوم الأساسية في 2026-12-04 [مصدر المؤشر](https://github.com/FasterXML/jackson-core)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ObjectMapper, @JsonProperty, @JsonTypeInfo` | Rust struct/enum and codec |
| `@JsonIgnoreProperties, @JsonCreator, defaults` | قابلة للتحقق |

## انقل الوظيفة

إلغاء قواعد تسلسل أجسام جافا واسم كل ميدان من مجالات البروتوكول، وضمان التمثيل الخارجي للشركة مع اختبارات العقد، ونقل الرموز المطلوبة في النص فقط.

### DTO, fields and polymorphism

وفروا أسماء الأسلاك وقيم المميزين عند نقل النماذج، ونشأت مجموعة من الإجراءات تؤدي إلى فروع صريحة.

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

هَربَ كُلّ نوع تاريخي من الجسمِ.

### التقصير والتطابق في النسخ

تحديد ما يجب فعله بالميادين المجهولة والمفقودة والباطلة، وضع نسخة للدائرة عندما يتغير معنى الجسم.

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

اقرأ الخيال القديم والنسخة غير المدعومة.

## تحقّق من النتيجة

Compare the same JSONs for dates, nulls, unknown fields, enum and nested collections.

## ما يدعمه FFCrate

ويمكن ترك الخادم جاكسون خلف محطة API السابقة، وفيما يتعلق بشركة Rust، تختار صراحة نهج التسلسل ومكانه في رسوم البناء.

[توثيق FFCrate](/ar/guides/project-structure/) · [المصدر الرئيسي](https://github.com/FasterXML/jackson-core)
