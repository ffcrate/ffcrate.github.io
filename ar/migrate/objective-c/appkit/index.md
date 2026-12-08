# AppKit ⁇ FFCrate

SDK ; Needs an adapter

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `NSWindow, NSWindowController, NSMenu` | `WindowSpec, TitleBar, ContextMenu` |
| `target/action, becomeFirstResponder` | الحدث: ElementRef |

## انقل الوظيفة

وفّر التمثال، ونزو، والوسادة إلى المضيف أولاً.

### ويندو، وحاسوب الأدوات والقائمة

تفقد القائمة الأصلية ونموذج النشّط وتعدد الوجوه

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

حرك التركيز بين النوافذ واتصل بالقيادة من قائمة السياق

[مرجع المثال](/ar/libraries/desktop/)

### سلسلة المستجيبين والمستجيب الأول

(لينك) يرسم الإجراءات على النافذة ركز على مضيف مفتاح العقد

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

بعد إغلاق نافذة الطفل، يعود التركيز إلى النافذة الأم.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من اختصارات Cmd، أنواع الجر، شاشات متعددة لإدارة شؤون الإعلام وإغلاق النافذة مع نظام رقم هاتف نشط.

## ما يدعمه FFCrate

وثالثاً، تُلزم شركة NSView، وسير عمل الوثائق، وملزمات شركة AppKit.

[توثيق FFCrate](/ar/libraries/desktop/) · [المصدر الرئيسي](https://developer.apple.com/documentation/appkit)
