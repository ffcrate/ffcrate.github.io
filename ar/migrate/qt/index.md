# Qt / QML ⁇ FFCrate

سجّل النموذج وسلوك الترتيب والتحديد لواجهة Qt قبل إعادة كتابتها بـ JSX.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Item, property, signal, Connections` | Node, State and Action |
| `anchors, RowLayout, ColumnLayout` | الفيو والبرغوث والشبكة والحدود |
| `QAbstractItemModel, dataChanged, QML delegate` | ffcrate-table, ID strings, visible records |
| `QThread, queued signal, Job` | كتيب واستضافة ورسائل مطبوعة |
| `Qt Multimedia, QWindow, platform plugin` | مجموعات النظام، ويندو سبيك، القدرات المضيفة |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### QML Tree, Properties and Signals

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```qml
import QtQuick
import QtQuick.Layouts

RowLayout {
    required property string title
    required property bool urgent
    Text { text: parent.title }
    Text { visible: parent.urgent; text: "Urgent" }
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

### المحاضر الموجزة والمخططات والعروض

- مرساة منفصلة للمواقع من مرساة متداخلة، وأحجام وحوادث، وإعادة تجميع مرساة معقدة في مجموعات.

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

Resize the window and enable scaling.

[مرجع المثال](/ar/libraries/layout/)

### الجداول النموذجية والمندوبون

تحيي بيانات الخيط، وجهة نظر الخلية، والإخطار بالتغيير، أرسلوا الفرز والمرشح إلى الجزء الاختباري.

`table.rs`

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Text text={caption}/>
            <Button key={filter} action={filter} label="One day / three days"/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Update one buyer without lose the active string and filter.

[مرجع المثال](/ar/libraries/table/)

### Streams and queued connection

ويأخذ الرمز الحاسوبي البيانات التي تملكه، ويلاحظ ما الذي يعترضه من بقاء على مجرى نظام المعلومات الجغرافية، وعندما ينتهي المنتج.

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

Confirm the possibility of abolishing and closing the window during processing.

[مرجع المثال](/ar/libraries/hooks/#api)

### وحدات النظام والنوافذ والهدف

وضع مصفوفة لنظم وعمليات التشغيل المستهدفة أولاً، تحقق من المستضيفين الحقيقيين للتجهيز، لوحة المفاتيح، والوسائط المتعددة.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**التحقّق من التغييرات**

Run one scene on each host, including unavailable features.

3134 نجوم جيت هوب: قاعدة Qt في 2026-12-04. [مصدر المؤشر](https://github.com/qt/qtbase)

## مقارنة مع FFCrate

### العيون والنموذج

#### `Qt / QML`

(ج) ربطات سريعة ذات نطاق الترددات العالية والنموذجين C++/QObject (Ct Widgets) باستخدام ضوابطها ونماذجها.

[توثيق المشروع](https://doc.qt.io/qt-6/qtquick-index.html)

#### FFCrate

In FFCrate, Rust nodes and Action link the view to the typed model directly, and Scene can be published on the native host and in the semantic DOM.

[توثيق FFCrate](/ar/libraries/core/)

### الجدول والتقرير

#### `Qt / QML`

نموذج/نموذج وصلات Qt Model/View، والتمثيل والمندوبين في الزنزانة.

[توثيق المشروع](https://doc.qt.io/qt-6/model-view-programming.html)

#### FFCrate

The FFCrate Table accepts typed columns and stable string keys, and the period, filter, and selection can be verified by individual scenarios in a shared scene.

[توثيق FFCrate](/ar/libraries/table/)

## سجّل السلوك الأصلي

Inventory QObject lifetime, QAbstract ItemModel, QML bindings, Qt Quick Scene Graph and C++ modules. Specify where Linux/embedded is required.

## انقل الواجهة

يستعاض عن البنود ذات القيمة العالية والغطاء النباتي بالفيو/النودل، وتتطابق الإشارات/اللوحات مع العمل و &quot; سنابشوت &quot; ، والدول الافتراضية إلى &quot; ستايلز &quot; والانتقال، وتترك مضيفا قائما له سطح مكرس خلال المرحلة الانتقالية.

## البيانات والمضيف

(أنقذوا تشكيلة (سي كيت) و(شيما - بالنسبة لمكتبات (C++)، استخدموا حدودكم الضيقة (ABI C) الخاصة بكم في طلب الاستقبال والرسائل المطبعية.

## قارن النسختين

Compare sorting and delegates, hotkeys, system IME, screen reader and running platform before deleting the previous host.

[توثيق المشروع](https://doc.qt.io/qt-6/qtqml-index.html)

## المكتبات والأدوات

- [GStreamer](/ar/migrate/qt/gstreamer/index.md)
- [Qt Quick / QML](/ar/migrate/qt/qt-quick/index.md)
- [Qt Multimedia](/ar/migrate/qt/qt-multimedia/index.md)
- [ملعونة مدمجة/رسوم بيانية مدمجة](/ar/migrate/qt/embedded/index.md)
- [Qt Graphs](/ar/migrate/qt/qt-graphs/index.md)
- [Qt Model/View](/ar/migrate/qt/qt-model-view/index.md)
- [Qt SQL](/ar/migrate/qt/qt-sql/index.md)
- [Wayland / Linux officetop](/ar/migrate/qt/wayland/index.md)
