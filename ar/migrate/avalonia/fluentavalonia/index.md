# FluentAvalonia ⁇ FFCrate

المكتبة؛ التغطية الجزئية

1,630 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/amwx/FluentAvalonia)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `NavigationView, ContentDialog, SettingsExpander` | `NavigationStack, Dialog, Disclosure` |
| `FluentAvaloniaTheme, SymbolIcon` | ColorRole and Typed Icon |

## انقل الوظيفة

Match NavigationView, title, InfoBar and Fluent themes with View, NavigationStack, Toast and custom hat. Save state and team roles.

### NavigationView, ContentDialog and Settings

حرّكْ الرأسَ، المحتوى الذي تَفْهمُ، ومركزه، ويُخزّنُ طبقةَ الملاحةَ والطريقةِ بشكل مستقل.

`disclosure.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

**التحقّق من التغييرات**

افتحي الإطارات، غيّري الحساب وارجعي

[مرجع المثال](/ar/components/disclosure/)

### الموضوع والآيسكون

(ب) نماذج لموضوعات المطابقة ومتغيرات إيكون، تحقق من التناقض العام وأسماء المعاملات الرملية.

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

تفقد الموضوع مع قائمة السياقات النشطة.

[مرجع المثال](/ar/libraries/theme/)

## تحقّق من النتيجة

التحقق من الكشف عن المعلومات المتعلقة بالملاحة وتوسيع نطاق النظام، والتركيز على العودة، وموضوع مضيفين.

## ما يدعمه FFCrate

استخدام FFCrate موضوع للتفاعل المشترك و تكييف أماكنك المرئية للمنبر الصحيح

[توثيق FFCrate](/ar/libraries/controls/) · [المصدر الرئيسي](https://github.com/amwx/FluentAvalonia)
