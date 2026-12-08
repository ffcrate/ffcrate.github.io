# WinUI / Windows App SDK ⁇ FFCrate

انقل نافذة أو صفحة WinUI. أبقِ تنشيط Windows وحزمه ضمن المضيف.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `WinUI XAML, x:Bind, ItemsRepeater` | (نود)، انظر، وظيفة خطية! |
| `AppWindow, Window, ExtendsContentIntoTitleBar` | WindowSpec and TitleBar |
| `AutomationPeer, FocusManager` | Node and ElementRef semantics |
| `AppInstance, protocol activation, Package identity` | `DeepLinks, host lifecycle, packaging` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### العناصر، X:Bind and DataTemplate

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```xaml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            Orientation="Horizontal" Spacing="8">
  <TextBlock Text="{Binding Title}" />
  <TextBlock Text="Urgent" Visibility="{Binding BadgeVisibility}" />
</StackPanel>
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**التحقّق من التغييرات**

Toggle the flag and keep the enclosing row identity unchanged.

### Windows, AppWindow and Title Bar

حركوا مواقع الكبسولة وطرقها وطرقها ومناطقها التفاعلية، وضبطوا مدى توافر الأزرار وسحبها وهبها.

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

Drag the window and check maximize/restore from the keyboard.

[مرجع المثال](/ar/libraries/desktop/)

### الأدوار والعمل والتركيز

وفر دور العنصر واسمه واجراءاته المتاحة وركزه على صفحة مدمجة تحقق بشكل منفصل من التحول بين شجرته ومسرحه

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

Find the field through UI Automation and perform the focus action.

[مرجع المثال](/ar/libraries/hooks/#api)

### دورة الحياة، التنشيط، MSIX

تجهيز تنشيط الحالات المفتوحة والمغلقة - تسجيل البروتوكول في طريقة التسليم المختارة والتحقق من صيغة الطرد.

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

فتح وصلة واحدة لكلا ولايتي العملية، ثم التحقق من التحديث.

8.662 غيت هوب نجوم وينوي حتى 2026-12-04. [مصدر المؤشر](https://github.com/microsoft/microsoft-ui-xaml)

## مقارنة مع FFCrate

### Interface and OS

#### `WinUI / Windows App SDK`

ويوفر وينوي 3 ضوابط محلية لمركبات Windows، كما يوفر تكامل Windows App SDK.

[توثيق المشروع](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/)

#### FFCrate

FFCrate تنفذ تنفيذا مشتركا Rust شجرة macOS, Windows, iOS, Android و (ويب) Windows يربط المضيف النافذة، MSIX، التفعيل، التشغيل الأوتوماتيكي إلى الموقع.

[توثيق FFCrate](/ar/libraries/desktop/)

### الإمداد والتنشيط الخارجي

#### `WinUI / Windows App SDK`

The Windows App SDK :: توفير آليات تنشيطية وربطها بهوية مجموعة التدابير.

[توثيق المشروع](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/integrate-sharesheet-receive)

#### FFCrate

FFCrate ويتيح نموذج واحد تنفيذ أوامر النوافذ، والحصول على وصلة عميقة، والحصول على بيانات هدف التقاسم. Windows بيان.

[توثيق FFCrate](/ar/api/#ffcrate-share)

## سجّل السلوك الأصلي

Find XAML islands, custom templates, AppInstance, MSIX activation, WindowId, and controls available through the UIA.

## انقل الواجهة

نقل النافذة والقيادة الأساسية إلى التطبيق/المشهد، بالنسبة للأسطح الأصلية القائمة، تحقق من الإمداد ونقل الحدث من مالك الشبكة.

## البيانات والمضيف

حافظ على هويّة الحزمة وشكل البيانات تحرّك النشاطات وتحدّد الهدف جنباً إلى جنب مع الأدوار البيانية والثامنة لشجرة FFCrate.

## قارن النسختين

تشغيل تحديث MSIX، مفتوحة من صحيفة Share، والتركيز على المناصرة، ومختلف إدارة شؤون الإعلام، وإطلاق حالة ثانية.

[توثيق المشروع](https://learn.microsoft.com/en-us/windows/apps/winui/)

## المكتبات والأدوات

- [SQLite](/ar/migrate/winui/sqlite/index.md)
- [sqlite-net-pcl](/ar/migrate/winui/sqlite-net/index.md)
- [مفففام/ماوي](/ar/migrate/winui/community-toolkit/index.md)
- [مجموعة الأدوات المجتمعية Windows](/ar/migrate/winui/winui-community-toolkit/index.md)
- [Microsoft Edge WebView2](/ar/migrate/winui/webview2/index.md)
