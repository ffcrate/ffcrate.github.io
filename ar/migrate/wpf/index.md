# WPF ⁇ FFCrate

انقل واجهة XAML وتحقّق من الارتباطات والأوامر والتحقّق من المدخلات.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `UserControl, DataTemplate, ItemsControl` | (نود)، انظر، وظيفة خطية! |
| `DataContext, ICommand, INotifyPropertyChanged` | `Scene::update, StoreSignal, Context` |
| `ResourceDictionary, Grid, Adorner` | `View, grid, ColorRole, Layer` |
| `Window, Dispatcher, AutomationPeer` | WindowSpec, Events and Node Semantics |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### XAML and Datatemplate

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
              ItemsSource="{Binding Orders}">
  <ItemsControl.ItemTemplate>
    <DataTemplate><TextBlock Text="{Binding Title}"/></DataTemplate>
  </ItemsControl.ItemTemplate>
</ItemsControl>
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**التحقّق من التغييرات**

Reorder two records with the same title and check that their identities stay distinct.

### Binding, ICommand and View Model

اختيار قيم نموذجية في العارضات، يمكن أن يُحدد في حساب التوافر، والملكية التي تم تحديدها في الاشتراك.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**التحقّق من التغييرات**

For the same model, check for visual enabled and action with the same rule.

### الموارد، والقرائن، والآدورنير

نقل الموارد إلى قواعد المنافذ والمخططات (أدورنر)، الذي يقاس بالقياس إلى البند، يعبر عن طبقة الموقع.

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

تحقق من الموضوعين، إدارة شؤون الإعلام، وظهور طبقة أعلى من الإطار.

[مرجع المثال](/ar/libraries/layout/)

### Windows, Dispatcher and UI Automation

إرسال النوافذ والقيادات عبر المضيف، والتحقق بشكل منفصل من الأدوار والتركيز مع Windows أوتوماتيكية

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

اختبار البداية الباردة، مالك الموديل، تاب وتوقيع القراءة.

[مرجع المثال](/ar/libraries/desktop/)

7773 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/dotnet/wpf)

## مقارنة مع FFCrate

### النموذج والوصلات البينية

#### `WPF`

WPF links XAML templates to commands and binding on Windows.

[توثيق المشروع](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

#### FFCrate

FFCrate يصف الحالة والأعمال في Rust ثم يستخدم شجرة مشتركة لـ Windows وغيرها من المضيفات

[توثيق FFCrate](/ar/libraries/core/)

### Windows and documents

#### `WPF`

WPF يدمج النوافذ الأصلية، والطباعة، Windows التفاعلات المكتبية

[توثيق المشروع](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/windows/)

#### FFCrate

وتضيف شركة FFCrate أوامرها الخاصة بالنافذة، وحانة اللقب، ومراقبة الأحداث. ويمكن للشاشة المشتركة أن تستخدم وثائق النظام، والطباعة، والرقم المستهدف للتقاسم الوارد عن طريق مجموعة FFCrate.

[توثيق FFCrate](/ar/libraries/desktop/)

## سجّل السلوك الأصلي

Remove IDataErrorInfo, ICommand, ObservableCollection, virtualizing panels, Dispatcher and custom UI Automation provider.

## انقل الواجهة

تحويل نظام التحكم إلى وظائف النويدات، طاولة إلى ffcrate-table مع بطاقة هوية مستقرة، أوامر للعمل، ترك النافذة مع HWND إلى المضيف القديم حتى تدقق في الميناء.

## البيانات والمضيف

Reuse the HTTP/IPC domain contract. Match View Model participates to the scene model. The interprocess Library connect on the application side.

## قارن النسختين

تحقق من وحدة التشغيل الآلي، وشاشة متعددة لإدارة شؤون الإعلام، وطلبات التأشيرات، ومدخلات رقمية محلية، وفرز طاولات كبيرة.

[توثيق المشروع](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

## المكتبات والأدوات

- [SQLite](/ar/migrate/wpf/sqlite/index.md)
- [MahApps.Metro](/ar/migrate/wpf/mahapps/index.md)
- [WinUI / Windows App SDK](/ar/migrate/wpf/winui/index.md)
- [SkiaSharp](/ar/migrate/wpf/skia-sharp/index.md)
- [sqlite-net-pcl](/ar/migrate/wpf/sqlite-net/index.md)
- [مفففام/ماوي](/ar/migrate/wpf/community-toolkit/index.md)
- [Microsoft Edge WebView2](/ar/migrate/wpf/webview2/index.md)
