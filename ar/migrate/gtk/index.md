# GTK ⁇ FFCrate

انقل واجهة GTK واحدة واختبر الإجراءات وتركيز لوحة المفاتيح وتحديد القائمة.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `GtkBuilder, GtkWidget, GSignal` | `View, Rust Node, Action` |
| `GLib MainContext, Idle, GTask` | العامل وخط الفريق |
| `GListModel, GtkListItemFactory, SelectionModel` | المرآة، تسجيل المفتاح |
| `AdwApplicationWindow, GtkSettings` | `WindowSpec, ColorRole, host adapter` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### الأرامل والممتلكات والإشارات

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use gtk4 as gtk;
use gtk::prelude::*;

fn order_row(title: &str, urgent: bool) -> gtk::Box {
    let row = gtk::Box::new(gtk::Orientation::Horizontal, 8);
    row.append(&gtk::Label::new(Some(title)));
    if urgent { row.append(&gtk::Label::new(Some("Urgent"))); }
    row
}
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

### MainContext and Asynchrony

وفر مدى الحياة للمكيِّف الأصلي في دورته، وينقل الجسر النتيجة إلى موقع الحادث من خلال حدث مكرس.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**التحقّق من التغييرات**

أغلق النافذة قبل إتمام المهمة، تحقق من أجل الإلغاء.

[مرجع المثال](/ar/libraries/hooks/#api)

### ListView, factories and selection

إعادة كتابة مصنع الخط ونموذج الاختيار بشكل منفصل.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**التحقّق من التغييرات**

وعند الفرز، يسلط الضوء على نفس السجل، ولا يزال التمساح داخل النطاق الجديد.

[مرجع المثال](/ar/components/virtual-rows/)

### Libadwaita, themes and hosts

تحركوا و أحجامكم تحققوا من مضيف نظام المنصات المستهدفة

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

On a supported host, shift the topic and repeat the window size test.

[مرجع المثال](/ar/libraries/theme/)

1,719 GitHub ; GTK mirror stars at 2026-12-04. [مصدر المؤشر](https://github.com/GNOME/gtk)

## مقارنة مع FFCrate

### التطورات البينية

#### `GTK`

وتستخدم الشبكة العالمية لسواتل الملاحة خصائص وإشارة ومخططات ودورات تنظيم المناسبات.

[توثيق المشروع](https://docs.gtk.org/gtk4/)

#### FFCrate

وتبني شركة FFCrate نافذة محلية أو إدارة شؤون السلامة والأمن من عقدة Rust من نوعها، وتعود مهام النظام إلى الجهة المضيفة، ويمكن استنساخ نظام الشاشة بدون الشاشة في &quot; تيتيكيت &quot; .

[توثيق FFCrate](/ar/libraries/core/)

### المكونات التصحيحية

#### `GTK`

(ليبادواتا) تقوم ببناء شاشات متكيفة لـ (جي تي كي) مع اتفاقيات بصرية محددة.

[توثيق المشروع](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)

#### FFCrate

FFCrate تجمع بين المواضيع، وطبقات التصميم و البوب إلى مكونات مشتركة، مجموعة واحدة من الملوك تعمل عندما تنقل الشاشة من حاسوب مكتبي إلى مضيف متنقل أو متجول

[توثيق FFCrate](/ar/libraries/theme/)

## سجّل السلوك الأصلي

تحديد الممتلكات والاجراءات التي تخص الحكومة، و/أو القطاع الخاص/الموارد، والسياق الرئيسي لشبكة غليب، ووايلاند/X11/الاستحقاقات.

## انقل الواجهة

وبالنسبة إلى الطيار، استخدم مضيفاً مدعوماً من طراز FFCrate، وحاويات إعادة كتابة، وإشارات، وقائمة موديل، ويمكن أن ينقذ طيار الشبكة منتوج GTK إلى لينكس أثناء عملية النقل.

## البيانات والمضيف

أعيدوا إرسال اشتراكات كبيرة إلى أحداث المالك أنقذوا نظام التسجيل و (لينكس) من نفس العملية بينما تنقلون الشاشة

## قارن النسختين

مقارنةً بالتحرير المزدوج، و11 للتسجيل، واختيار الملفات، والعمل من جديد، وفي لينكس، تحديد المتطلبات المعتمدة على المضيف.

[توثيق المشروع](https://docs.gtk.org/gtk4/)

## المكتبات والأدوات

- [بلاي رايت](/ar/migrate/gtk/playwright/index.md)
- [SQLite](/ar/migrate/gtk/sqlite/index.md)
- [GStreamer](/ar/migrate/gtk/gstreamer/index.md)
- [gtk-rs](/ar/migrate/gtk/gtk-rs/index.md)
- [GLib / GObject](/ar/migrate/gtk/glib/index.md)
- [libadwaita](/ar/migrate/gtk/libadwaita/index.md)
- [Wayland / Linux officetop](/ar/migrate/gtk/wayland/index.md)
