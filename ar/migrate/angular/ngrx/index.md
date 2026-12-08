# NgRx ⁇ FFCrate

المكتبة؛ التغطية الجزئية

339 8 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/ngrx/platform)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `createReducer, createSelector, store.dispatch` | نوع الرسالة والحد منها والعاطفة |
| `createEffect, EntityAdapter, ofType` | القيادة وصلاحية الاستفسار والرقم القياسي |

## انقل الوظيفة

التركيز على الإجراء ⁇ الحد من التأثيرات الجانبية والتأثيرات، وإنقاذ العمل، وإعادة التلاعب، ونقل الاشتراكات إلى الصور القابلة للحساب، ووضع تنفيذ المنظمة خلف الخدمة.

### التخزين والإجراءات والاختيار

إعادة جدولة التحولات والتطبيع، وترك المختارين ينظفون ويتذكرون فقط الأغلى.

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

تشغيل سجل إجراءات المدخلات ومقارنة النتيجة.

### الآثار، تجهيز الكيانات والأعراف

أرفقوا مكتب المراقبة الداخلية بحدث محدد وبطاقة الهوية أبقوا مفتاح التحصيل وخطأ تشغيل الشبكة فرعاً منفصلاً من النموذج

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

تحقق من إلغاء الحمولة السابقة وعدم وجود مجموعة مزدوجة.

## تحقّق من النتيجة

إعادة تشغيل سجلات العمل، إلغاء الأثر، وتحديث أحد النطاقات المحجوبة.

## ما يدعمه FFCrate

ولا يمكن نقل إنتاج رموز الـ (NgRx)، وآثار التكامل، وأدوات التخزين، واستخدام DevTools FFCrate في حالة المرحلة.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://ngrx.io/guide/store)
