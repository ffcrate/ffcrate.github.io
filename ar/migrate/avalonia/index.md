# Avalonia ⁇ FFCrate

انقل ارتباطات XAML وأنماط الموارد لشاشة، ثم اختبرها على كل نظام سطح مكتب مستهدف.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `.axaml, DataTemplate, UserControl` | نود، نظرة، وظيفة التجمع! |
| `ReactiveCommand, WhenAnyValue` | `use_effect, State, StoreSignal` |
| `Styles, :pointerover, Grid` | فيو، صفوف، أدوار لونِ! |
| `ApplicationLifetime, TopLevel` | WindowSpec, platform adapters |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### AXAML، النماذج والضوابط

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="https://github.com/avaloniaui" ItemsSource="{Binding Orders}">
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

### وحدة الاسترجاع والأفرقة

حدد الصورة التي تراها و أهلية القيادة و وقت التنظيف اضغط على المستجدات فقط بعد أن تغير المصدر

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**التحقّق من التغييرات**

تحقق من اشتراكين وإطلاق واحد عند المغادرة

[مرجع المثال](/ar/libraries/hooks/#api)

### الإطارات والطبقات والحوادث

يستعاض عن المختارين بخيارات وفصول صريحة.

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

check hover, focus and system change light theme.

[مرجع المثال](/ar/libraries/theme/)

### مضيفو النوافذ ومصفوفة منصة

نشر عملية الإطلاق للتأكد من صحتها FFCrate المضيفون - قبل التحول، كانت سمات نظام التحقق، وإدارة شؤون الإعلام، ودعم تيسير الوصول إلى نظام العمليات المستهدفة.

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

تحقق من إغلاق نافذة الطفل ومن الحالة الرئيسية المتبقية.

[مرجع المثال](/ar/libraries/desktop/)

31,912 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/AvaloniaUI/Avalonia)

## مقارنة مع FFCrate

### علامة على مختلف المضيفات

#### `Avalonia`

يستخدم (أفالونيا) (XAML)، مرساة ونماذج لـ (UI) عبر المزيجات.

[توثيق المشروع](https://docs.avaloniaui.net/)

#### FFCrate

FFCrate يصف عرض العرض Rust تفصل بين النموذج والمضيف، والنواتج التي تستضيف شبكة ويب هي عناصر من إدارة الشؤون الإدارية لنفس العقد.

[توثيق FFCrate](/ar/libraries/core/)

### الافتتاح والانتقال

#### `Avalonia`

وتربط أفلونيا حالة الشاشة وآراء الأطفال من خلال النماذج والممتلكات.

[توثيق المشروع](https://docs.avaloniaui.net/docs/basics/data/data-binding/)

#### FFCrate

في FFCrate، يمكنك تخزين الولاية على طريقها، ومحرر منفصل مع شركة GlobalId يمكن نقله بين طبقة وعلامة خطية.

[توثيق FFCrate](/ar/components/portal/)

## سجّل السلوك الأصلي

Mark Styles/TemplatedControl, IDataTemplate, Dispatcher and the Linux, macOS, Windows, iOS, Android, Web platforms.

## انقل الواجهة

حوّل (فيو موديل) إلى طلقات واجراءات، وقاموس للموارد إلى كسور، وحول قوائم/مينو إلى نود، واختيار مضيف تجريبي لمنصات المشاريع الفعلية.

## البيانات والمضيف

(ب) أن تجعل حدود خدمات إعادة التأهيل والخدمات النظامية واضحة، وأن تترك الرمز C# خلف البروتوكول عند الضرورة، وأن تتفق على تمديدات سكيا ومعايير اختبارها.

## قارن النسختين

Compare focus traversal and clipboard, text input and UI shot separately on native and web hosts.

[توثيق المشروع](https://docs.avaloniaui.net/)

## المكتبات والأدوات

- [ReactiveUI](/ar/migrate/avalonia/reactiveui/index.md)
- [SkiaSharp](/ar/migrate/avalonia/skia-sharp/index.md)
- [مفففام/ماوي](/ar/migrate/avalonia/community-toolkit/index.md)
- [FluentAvalonia](/ar/migrate/avalonia/fluentavalonia/index.md)
- [Microsoft Edge WebView2](/ar/migrate/avalonia/webview2/index.md)
- [Wayland / Linux officetop](/ar/migrate/avalonia/wayland/index.md)
