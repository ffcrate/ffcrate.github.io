# Java / JVM ⁇ FFCrate

استبدل واجهة Swing واحدة مع إبقاء نموذجها، وشغّل المهام الطويلة خارج خيط توجيه الأحداث.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Awt EventQueue, Swing JFrame, JavaFX Stage` | (ويندو سبيك)، (سين)، أوامر النافذة |
| `ActionListener, ObservableValue` | `Action, Model, HookEvent` |
| `TableModel, TableView, RowSorter` | ffcrate-table, stable recording |
| `JDBC, Hibernate, Bean Validation` | ميناء الخدمات، ffcrate-db، أنواع يمكن التحقق منها |
| `SwingWorker, Task<V>, Executor` | كتيب ورسالة وإلغاء |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### Windows, panels and streams

لا تُحوّلْ النوافذَ و الألواحَ المُشَارَدةَ بشكل منفصل لا تَحْوّلَ مُكالماتَ EDT أَو FX التطبيقيةِ إلى Rust حَسبَ.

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

افتح النافذة الثانية وتحقق من مسار الأعمال بواسطة هوية النافذة

[مرجع المثال](/ar/libraries/desktop/)

### المستمعون، الجافابين والامتيازات

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```java
import javax.swing.*;

final class Counter extends JPanel {
    private int count;

    Counter() {
        setLayout(new BoxLayout(this, BoxLayout.Y_AXIS));
        var status = new JLabel("Count 0");
        var increment = new JButton("Add");
        var reset = new JButton("Reset");
        increment.addActionListener(event -> status.setText("Count " + ++count));
        reset.addActionListener(event -> {
            count = 0;
            status.setText("Count 0");
        });
        add(status);
        add(increment);
        add(reset);
    }
}
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**التحقّق من التغييرات**

Press Add twice, then Reset. The counter shows 2 and then 0.

### نماذج الجدول والاختيار

حركوا الطوابق و صنفوا للعلامات وخزنوا الخيار بواسطة بطاقة الهوية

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

Sort and filter the table, then execute a command over the selected order.

[مرجع المثال](/ar/libraries/table/)

### JVM Code, SQL and Validation

توفير خدمات آلية التحقق المشتركة للعقد الذي تخدم فيه طلبات أخرى، ونقل طلبات المعاملات المحلية إلى الأول Rust متكيفة

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**التحقّق من التغييرات**

تحقق من إخفاق المعاملات، تكرارها، وسلسلتها بالاقتباسات كمقياس.

### العمليات الطويلة الأجل

نقل الرسائل إلى مفتاح المهمة، تحديث الشجرة في مجرى الهواء عبر الحدث المرحلي.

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

تشغيل العملية والتأكد من أن وحدة التفتيش المشتركة تبقى متاحة، ثم إلغاء.

[مرجع المثال](/ar/libraries/hooks/#api)

23,605 GitHub · OpenJDK stars at 2026-12-04. [مصدر المؤشر](https://github.com/openjdk/jdk)

## مقارنة مع FFCrate

### عدد الشباب والأحداث

#### `Java / JVM`

ويجمع الاتحاد بين الأفرقة وبين مديري البرامج، وترتبط الإجراءات والمستجدات بمدير الحدث المعني بمسألة الأسلحة النووية.

[توثيق المشروع](https://docs.oracle.com/javase/tutorial/uiswing/concurrency/dispatch.html)

#### FFCrate

FFCrate يسمح لك بتحفيز الإجراءات بشكل صريح من خلال Scene::update وتجمع مخططات من عقدة Rust

[توثيق FFCrate](/ar/libraries/core/)

### ويندو وويب

#### `Java / JVM`

تجمعات (جافا فاكس) تتغير إلى صور المشهد وتخلق نوافذ خشبية مستقلة

[توثيق المشروع](https://openjfx.io/openjfx-docs/)

#### FFCrate

FFCrate ويستخدم نموذجاً واحداً للمدخلات وإدارة النوافذ ونموذج UI ويمكن تجريب شاشة الطاولة على الشبكة العالمية مع خادم برنامج الرصد المشترك السابق وفتحها محلياً بصورة منفصلة.

[توثيق FFCrate](/ar/libraries/desktop/)

## سجّل السلوك الأصلي

(ب) فئات منفصلة من وحدات التنفيذ المشترك من مكاتب إدارة الشؤون الإدارية، ومهام المعلومات الأساسية، وقواعد الأعمال التجارية.

## انقل الواجهة

ترك الربيع أو JVM الخدمات وراء القديم API- يستعاض عن الألواح والمستمعين بالمشهد/الرقم، والجدول موديل بالخيوط التي لها مواصفات ثابتة ومحددات الهوية. ffcrate-table.

## البيانات والمضيف

حرك (جي دي بي سي) و فرز الملفات عن طريق عقد صريح Androidلا تُستَخَذْ استهلاكاً مُباشراً للنشاط، فبالنسبة لطيار (سوينج) على (لينكس) يُستخدم مُضيف مُتَجَرِف أو يُنقذ الحاوية الأصلية الحالية.

## قارن النسختين

Compare string exporting, localization sorting, imitating a long DAO, and completing an application in an unsupported environment.

[توثيق المشروع](https://docs.oracle.com/javase/tutorial/uiswing/)

## المكتبات والأدوات

- [JUnit](/ar/migrate/java/junit/index.md)
- [Hibernate ORM](/ar/migrate/java/hibernate/index.md)
- [JavaFX / OpenJFX](/ar/migrate/java/javafx/index.md)
- [جاكسون](/ar/migrate/java/jackson/index.md)
- [JDBC](/ar/migrate/java/jdbc/index.md)
- [٠٠/١٠-٠٠/١٣ جلسة مغلقة غرفة الاجتماع ٢](/ar/migrate/java/room/index.md)
- [Swing / AWT](/ar/migrate/java/swing/index.md)
- [WorkManager](/ar/migrate/java/workmanager/index.md)
