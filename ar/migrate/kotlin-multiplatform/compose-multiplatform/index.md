# Compose Multiplatform ⁇ FFCrate

UI-tulkit · Partial coating

19,513 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/JetBrains/compose-multiplatform)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Composable, Row, Column, MaterialTheme` | `View, Node, ColorRole` |
| `remember, derivedStateOf, DisposableEffect` | `use_state, use_derived, use_effect` |

## انقل الوظيفة

نقل المركبات، المُعدّل، التذكّر والتركيبية إلى النظام، التوافر بشكل منفصل، تُنخفض الإطلاقات المشتركة المعقدة حسب المُضيفين المستهدفين.

### قابلة للتعديل وموضوعها

حرّكوا مواقع التخطيط و ترتيب أجهزة القياس، استخدموا الألوان الرملية كعلامات تطبيق على جميع المُضيفين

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

Compare sizes and font on Android and officetop.

[مرجع المثال](/ar/libraries/layout/)

### آثار الدولة والجانب

في الواقع، حرّر الموارد عندما تغيّر المعالين.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**التحقّق من التغييرات**

Remodel the card, then delete it and check the cleanup.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

Contrast constraints, layout direction, animation, and lifecycle model of Android, iOS, and the Web.

## ما يدعمه FFCrate

ولا يُدمج تلقائياً في غابة Rust.

[توثيق FFCrate](/ar/libraries/layout/) · [المصدر الرئيسي](https://www.jetbrains.com/compose-multiplatform/)
