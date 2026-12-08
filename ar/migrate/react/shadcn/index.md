# Shadcn/ui ⁇ FFCrate

المكتبة؛ التغطية الجزئية

902 129 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/shadcn-ui/ui)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `components.json, CSS variables, cva` | Theme, ColorRole, component parameters |
| `Button, Dialog, DropdownMenu, Sheet` | `Button, Dialog, ContextMenu, BottomSheet` |

## انقل الوظيفة

إبحث عن رمز المصدر المُولّد في مشروعك، إجعل التصميم يُحدّد أدواراً، متغيرات إلى بيئات (بوتون) و(فيو)

### المصادر والتكسينات المولدة

اقرأ المكونات الأصلية في الطلب، المتغيرات المحسوبة من خلال الغلاف الجوي، تمرر على السمات ووظائفك الخاصة بـ (Rust).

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

Compare visual variants and disabling states in both themes.

[مرجع المثال](/ar/libraries/theme/)

### استبدال العناصر

(ب) جمع المجموعة نفسها من عقدي FFCrate والتحقق من المتعاملين، ولم يعد سجل الطرف الثالث يقرأ الرمز الجديد.

`bottom_sheet.rs`

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

**التحقّق من التغييرات**

تحقق من الإفتتاح والتفاعل مع لوحة المفاتيح وإغلاق الطبعة

[مرجع المثال](/ar/components/bottom-sheet/)

## تحقّق من النتيجة

تحقق من حالة لوحة المفاتيح، وتناقض الموضوعين والطاولة على شاشة متنقلة صغيرة.

## ما يدعمه FFCrate

ولا يمكن نقل سجل الحزمة والاستيراد التلقائي لمكونات الوحدويات.

[توثيق FFCrate](/ar/libraries/theme/) · [المصدر الرئيسي](https://ui.shadcn.com/docs)
