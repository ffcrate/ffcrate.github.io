# Tailwind CSS ⁇ FFCrate

المعاطف الجزئية

99,118 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/tailwindlabs/tailwindcss)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `flex, grid, gap, p-*` | فيو و فصول |
| `dark:, hover:, sm:, arbitrary values` | دور الألوان، حالة اليو آي، مقاييس النوافذ |

## انقل الوظيفة

نقل الشحوم والفترات إلى الصفوف السيمنتية، يستعاض عن الرف/الاحتجاج والهوفر/المحور بدعم FFCrate مُرافق، خيارات الحجم المُحترفة، ضعها في مخطط.

### المرافق والرسوم

إعادة كتابة المرافق المدعومة بما يتفق مع FFCrate فصول دراسية - تمثل حقول فيو قيم خاصة بمنظمة الأمن والتعاون في أوروبا.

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

check direction, gap, wrap and min-size in a narrow container.

[مرجع المثال](/ar/libraries/layout/)

### المواضيع والطرائق

نقل معنى الموضوع بوصفه دوراً، وحساباً مفصّلاً عن القياس، واختيارات الإنزال من حالة المكوّن المعين.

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

غير الموضوع وكرر الاختبار على شاشة ضيقة وواسعة.

[مرجع المثال](/ar/libraries/theme/)

## تحقّق من النتيجة

Compare the order of overdefinitions, row transfers, sizes at 320 and 1440 px, RTL and high contrast.

## ما يدعمه FFCrate

The framework does not disassemble Tailwind config and arbitrary CSS on native canvas.

[توثيق FFCrate](/ar/guides/styling/) · [المصدر الرئيسي](https://tailwindcss.com/docs/styling-with-utility-classes)
