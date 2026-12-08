# WinUI / Windows App SDK ⁇ FFCrate

SDK ; Needs an adapter

8.662 غيت هوب نجوم وينوي حتى 2026-12-04. [مصدر المؤشر](https://github.com/microsoft/microsoft-ui-xaml)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `AppWindow, TitleBar, DesktopWindowXamlSource` | WindowSpec and TitleBar |
| `DependencyProperty, AutomationPeer` | Node, Properties and Semantic Actions |

## انقل الوظيفة

نقل الضوابط والمعالجين اللازمين لنظام &quot; XAML &quot; إلى &quot; Scene &quot; (Scene)، وإنقاذ التطبيق، ونظام MSIX، والإخطارات، وتكاملات برنامج HWND في إطار ملزِم مشترك.

### ويندو وكروم

منطقة سحب النقل وقيادة النوافذ جزر اكسامول بمدخلك الخاص وفر سطحاً محلياً منفصلاً

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**التحقّق من التغييرات**

check drag and drop and zoom between displays.

[مرجع المثال](/ar/libraries/desktop/)

### Control and AutomationPeer

تحديد الاسم والدور والقيادة المناسبة FFCrate- تُنفذ عمليات مناطق التركيز الإجبارية عن طريق &quot; إيمان ريف &quot; .

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**التحقّق من التغييرات**

تحققي من الملاح وركزي بعد إزالة البند

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من هدف الحصاد و(ديب لينك) في (كولد باد) و(ناردر) و(إدارة شؤون الإعلام)

## ما يدعمه FFCrate

نظام Windows يستخدم ضمادات مضيفة.

[توثيق FFCrate](/ar/libraries/desktop/) · [المصدر الرئيسي](https://learn.microsoft.com/en-us/windows/apps/winui/)
