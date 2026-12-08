# Wayland / Linux officetop ⁇ FFCrate

ضرورة إضافة

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `wl_surface, xdg_toplevel, configure` | مُضيف مُضيف، مُضيف Windows / macOS |
| `wl_seat, text-input, pointer` | الحدود بين الأحداث وويندو كومماند |

## انقل الوظيفة

تدبّر إذا كنت بحاجة إلى (لينكس) الأصلي بينما تنقذ (جي تي كي) السابق أو (كيت) أو (وينت) FFCrate على الشبكة، لاستضافة جديدة، تركيب مركب APIلوح مشبك، ومدخلات مكتبية وبوابات

### السطح والملف

بالنسبة لـ (وايلاند) أترك طبقة المنصات حتى يظهر المُضيف المنشود ويتحقق منها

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

التجربة المختلطة بين إدارة شؤون الإعلام والتغير الكامل في الشاشة.

[مرجع المثال](/ar/libraries/desktop/)

### المدخلات والمقعد والتكوين

(ج) تحويل أنشطة المدخلات وطلبات المشاريع الصغيرة والمتوسطة الحجم إلى بروتوكول للموقع، والبلد المضيف مسؤول عن سحب السطح والتركيز عليه ومدخلاته وإطلاقه.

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

تحقق من مفتاح لوحة المفاتيح وركز على النافذة الثانية.

## تحقّق من النتيجة

تحقق من التصعيد الجزئي، النسخ، رقم النظام، تركيز وايلاند، قارئ الشاشة، ونوافذ متعددة.

## ما يدعمه FFCrate

FFCrate لديه مضيفين من السكان الأصليين macOS/Windows/iOS/Androidلينكس تحتاج إلى دعم منفصل.

[توثيق FFCrate](/ar/libraries/desktop/) · [المصدر الرئيسي](https://wayland.freedesktop.org/docs/html/)
