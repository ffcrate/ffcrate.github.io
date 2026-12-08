# ملعونة مدمجة/رسوم بيانية مدمجة FFCrate

ضرورة إضافة

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `no_std, Display, Platform` | بروتوكول الكناشف الخارجية |
| `DrawTarget, dirty region` | Canvas, Limitation of Composition Area |

## انقل الوظيفة

عرض مختار، مدخلات، معدل إطارات، اترك Rust دليل بدون أن يُثبت مكان دعمه، يُعرّفُ كَانفاسكَ الخاصة وخط الأنابيب، ثمّ يُحرّكُ شاشة صغيرة واحدة.

### المدخلات والعرض والذاكرة

اغلقوا عرض الـ "إي بي آي" و نوع من المدخلات و ميزانية الذاكرة إختاروا شاشة واحدة قبل أن يهاجر التطبيق بأكمله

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

**التحقّق من التغييرات**

Measure memory and latency input on a particular tool.

### النواتج الثابتة والتحديثات الجزئية

إحداثيات المصيد، الأحجام، والمستجدات، إذا لم يكن لديك دعم، وفر إنتاج البطاقة للمكيّف.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**التحقّق من التغييرات**

تحقق من زوايا الشاشة ويعمل مع حد أدنى من العازل.

## تحقّق من النتيجة

جمع لوحة الأهداف، وقياس حركة/التصدع، والارتطام بالمس، وإعادة السحب دون تعجيل الأجهزة.

## ما يدعمه FFCrate

ليس هناك جهاز تخطيط البرامجيات الجاهزة، وجهاز تحديد المواقع، وأجهزة عرض في FFCrate.

[توثيق FFCrate](/ar/libraries/core/) · [المصدر الرئيسي](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)
