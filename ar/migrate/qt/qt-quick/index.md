# Qt Quick / QML ⁇ FFCrate

UI-tulkit · Partial coating

301 نجوم (جيت هوب) إعلانات كمية في 2026-12-04. [مصدر المؤشر](https://github.com/qt/qtdeclarative)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Item, Rectangle, anchors, property` | اليقظة، البارامترات والأدوار |
| `State, Transition, NumberAnimation` | بارامترات الحركة والإصابة بالجرعات والجرعات |

## انقل الوظيفة

إعادة كتابة الممتلكات والإشارات والجدول الزمني في المشهد والانتقال: بالنسبة للممتلكات الملزمة، تحسب القيمة في الصورة، والإجازة المركبة القائمة من نوع Qt بالنسبة للأسطح المزروعة.

### المكونات والملزمة والمراسي

نقل الأبعاد والممتلكات إلى مواقع واضحة Rust المدخلات - يستعاض عن المعالين من الفئة &quot; آندور &quot; بمخطط يؤكد فيه الاختبار الهندسة.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

غيري الباروكة وقارني الحدود الصحيحة

[مرجع المثال](/ar/libraries/layout/)

### الدول والانتقالات والمصافاة

اكتبي حالة دخولك و موقفك وما يحدث عندما تغيرين هدفك

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

In the middle of the animation, change the goal and comparison the result.

[مرجع المثال](/ar/libraries/animation/)

## تحقّق من النتيجة

تحقق من سرعة الانتقال وعكس مسارها، وأبعاد تصميم نظام تحديد وخفض الانبعاثات، والعقبات المتعددة، والمشاريع الصغيرة والمتوسطة الحجم، والتركيز.

## ما يدعمه FFCrate

ومترجم شفوي من طراز QML و QWidget ليسا جزءا من FFCrate.

[توثيق FFCrate](/ar/libraries/animation/) · [المصدر الرئيسي](https://doc.qt.io/qt-6/qtquick-index.html)
