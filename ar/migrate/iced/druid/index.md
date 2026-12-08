# Druid / Piet ⁇ FFCrate

الإطار: يحتاج إلى مكيف

9.695 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/linebender/druid)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Data, Lens, WidgetPod` | Scene, Scope and explicit inputs |
| `PaintCtx, Env, LifeCycle` | Graphics, ColorRole and the Effect |

## انقل الوظيفة

إذا كان المشروع قد استخدم تاريخياً (درويد)، اختار (دايات/لنس) و(ويدغ) دورة الحياة، عدسة لعنوان النموذج و(بيت باينتر) إلى (كانفاس).

### البيانات، والأقراص، والودغات

تحويل توقعات الصنوبر إلى وظيفة قراءة وكتابة، وتحديد الهوية الفرعية بصرف النظر عن القيمة.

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

وعندما يتم تحديث ميدان واحد، يحتفظ الفريق الآخر بحالته.

### Piet, Env and the Life Cycle

تحويل الموضوع إلى أدوار، وجذب العمليات إلى المواهب والموارد الناقلة قدر الإمكان، وإطلاق النار على دورة الحياة المنشودة في الواقع ومكيّفها.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Compare the topic, drawing and resource release.

[مرجع المثال](/ar/libraries/theme/)

## تحقّق من النتيجة

تحقق من التغيير في الهيكل المحروق، والتركيز، والمقاطعات، والنظم الإيكولوجية.

## ما يدعمه FFCrate

المساندة من القراصنة الخام والتخصصية ليست مدرجة في الوقت الحاضر.

[توثيق FFCrate](/ar/libraries/core/) · [المصدر الرئيسي](https://github.com/linebender/druid)
