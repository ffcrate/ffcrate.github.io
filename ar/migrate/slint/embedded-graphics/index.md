# FFCrate

المكتبة: تحتاج إلى مكيّف

355 1 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/embedded-graphics/embedded-graphics)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `DrawTarget, PrimitiveStyle, PixelColor` | ناقلات/كائنات، معدات احتياطية |
| `Display, OriginDimensions, framebuffer` | خط العرض |

## انقل الوظيفة

إختاروا سائق العرض وحولوا عمليات السحب إلى تنفيذ كانفاس إبدأوا بشاشة صغيرة مع مفاتيح مستقرة و عدلوا المدخلات وحجم الإطار و الذاكرة

### الخصائص والإحداثيات واللون

توفير القرار، والتقدير الجغرافي، والشكل الجزئي - يمكن التعبير عن أبسط الرموز بعبارات مشتركة؛ والتحقق من مدى توافق النواتج على العرض.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**التحقّق من التغييرات**

Compare the edges of the figure and the alpha on the target palette.

[مرجع المثال](/ar/components/icon/)

### Frame, memory and adapter of the tool

تحديد شكل الإطار و ترتيب مكالمات السائقين ستختبر تفاعل شاشة تجريبية واحدة قبل أن تغير بقية وحدة التفتيش المشتركة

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

تحقق من الحد من الذاكرة ومدخل دون مضيف نافذة.

## تحقّق من النتيجة

(ب) قياس تقييم النتائج، والميزانية الإطارية، والوقت المخصص للاستجابة للمدخلات على مجلس محدد.

## ما يدعمه FFCrate

اللوحة و القاذفة تحتاج إلى مضيفها الخاص

[توثيق FFCrate](/ar/libraries/core/) · [المصدر الرئيسي](https://docs.rs/embedded-graphics/latest/embedded_graphics/)
