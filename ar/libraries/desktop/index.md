# مضيف سطح المكتب

افتح نوافذ أصلية بشريط عنوان مخصّص واعرض عناصر التحكّم في شريط القوائم أو منطقة الإشعارات.

منابر - macOS Windows

يفتح مضيفا AppKit وWin32 عدّة نوافذ، ويختاران الملفات عبر حوارات النظام، ويقرآن الحافظة ويسجّلان خطوطًا مخصّصة.

يفتح `MenuBarExtra` لوحة FFCrate من شريط القوائم أو منطقة الإشعارات. يمكن أن يواصل `Worker` العمل عند إغلاق جميع النوافذ.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

في سطح المكتب، افتح النوافذ الثانية، انظر قائمة السياق وحالة الشاشة الكاملة.

## JSX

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

## Usage

```rust
use ffcrate::{ColorRole, GlobalId, Node, WindowSpec, component, hooks::Scope, view};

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
        <Column background_role={ColorRole::Surface} padding={9.0}>
            <Button key={toggle} action={toggle} label="WindowSpec preview"/>
            {window}
        </Column>
    }
}
```

## Rust API

### المضيف والنوافذ

- وتبدأ محطة [`Application`](/api/rust/ffcrate/desktop/struct.Application.html) وتحافظ على النوافذ والقيادات المحلية.
- ويوضح [`WindowSpec`](/api/rust/ffcrate/struct.WindowSpec.html) مسار النافذة وحجمها وتصميمها.
- [`WindowCommand`](/api/rust/ffcrate/enum.WindowCommand.html) نظام تطبيقات القيادة والنوافذ.
- [`WindowControl`](/api/rust/ffcrate/enum.WindowControl.html) - The action of the system design blue.

### نظام الخدمات

- [`MenuBarExtra`](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html) - Status element and pop-up panel.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) - معلومات أساسية.
- نظام [`FileDialog`](/api/rust/ffcrate/struct.FileDialog.html) يحدد اختيار الملفات.

## القيود

- الأوامر AppKit و Win32 تنفذ المضيف الأصلي.الجيومترية ومشهد التصميم يمكن عرضها مسبقا في Canvas-preview.
