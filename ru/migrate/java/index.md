# Java / JVM → FFCrate

Замените одно представление Swing, сохранив его модель. Выполняйте долгие задачи вне потока событий.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Awt EventQueue, Swing JFrame, JavaFX Stage` | WindowSpec, Scene, команды окна |
| `ActionListener, ObservableValue` | `Action, Model, HookEvent` |
| `TableModel, TableView, RowSorter` | ffcrate-table, стабильная запись |
| `JDBC, Hibernate, Bean Validation` | порт сервиса, ffcrate-db, проверяемые типы |
| `SwingWorker, Task<V>, Executor` | Worklet, сообщения и отмена |

## Как перенести

Перенесите один экран на тех же входных данных.

### Окна, панели и потоки

Окно и вложенные панели переведите отдельно. Не переносите вызовы EDT или FX Application Thread внутрь Rust-вычислений.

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

**Что проверить**

Откройте второе окно и проверьте маршрутизацию действий по ID окна.

[Документация к примеру](/ru/libraries/desktop/)

### Слушатели, JavaBeans и свойства

Покажите текущее число. Add увеличивает его, Reset возвращает к нулю. Значение хранит сам экран.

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

**Что проверить**

Нажмите Add дважды, затем Reset. Счётчик покажет 2, а затем 0.

### Табличные модели и выбор

Перенесите типы колонок и сортировку до разметки. Храните выбор по ID записи, поскольку индекс строки меняется при фильтрации.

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

**Что проверить**

Отсортируйте и отфильтруйте таблицу, затем выполните команду над выбранным заказом.

[Документация к примеру](/ru/libraries/table/)

### JVM-код, SQL и валидация

Сохраните JVM-сервис за контрактом там, где он обслуживает другие приложения. Локальные запросы с транзакциями перенесите в первый Rust-адаптер.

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

**Что проверить**

Проверьте сбой транзакции, повтор и строку с кавычками в качестве параметра.

### Длительные операции

Передавайте сообщения по ключу задачи. Обновляйте дерево в UI-потоке через событие прогресса.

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

**Что проверить**

Запустите операцию и убедитесь, что UI остаётся доступен, затем отмените.

[Документация к примеру](/ru/libraries/hooks/#api)

23 605 звёзд GitHub · OpenJDK на 2026-12-04. [Источник показателя](https://github.com/openjdk/jdk)

## Сравнение с FFCrate

### Раскладка и события

#### `Java / JVM`

Swing компонует панели layout-менеджерами, а действия и обновления привязаны к диспетчеру событий AWT.

[Документация](https://docs.oracle.com/javase/tutorial/uiswing/concurrency/dispatch.html)

#### FFCrate

FFCrate позволяет явно моделировать действия через Scene::update и собирать раскладку из общих Rust-узлов. Экран можно проверить в Testkit без запуска JVM.

[Документация FFCrate](/ru/libraries/core/)

### Окно и веб-пилот

#### `Java / JVM`

JavaFX группирует изменения в scene graph и создаёт независимые окна Stage.

[Документация](https://openjfx.io/openjfx-docs/)

#### FFCrate

FFCrate использует одну модель ввода, управления окном и UI. Экран с таблицей можно пилотировать на Web с прежним сервером JVM и отдельно открыть нативно.

[Документация FFCrate](/ru/libraries/desktop/)

## Исходное поведение

Отделите UI-классы от DAO, фоновых задач и бизнес-правил. Отметьте EDT/JavaFX Application Thread, JNI, специфичные модели таблиц и DAO-транзакции.

## Перенос представления

Оставьте Spring или JVM-сервисы за прежним API. Для UI замените панели и listeners на Scene/Node, TableModel — на строки со стабильными идентификаторами и ffcrate-table.

## Данные и хост

Перенесите JDBC, сортировку и файлы через явный контракт. Для Android оставьте потребление Intent у Activity. Для пилота Swing на Linux используйте браузерный хост или сохраните текущий нативный контейнер.

## Сравнение двух версий

Сравните экспорт строк, сортировку с локалью, имитацию долгого DAO и завершение приложения в неподдерживаемом окружении.

[Документация](https://docs.oracle.com/javase/tutorial/uiswing/)

## Библиотеки и инструменты

- [JUnit](/ru/migrate/java/junit/index.md)
- [Гибернатная ОРМ](/ru/migrate/java/hibernate/index.md)
- [JavaFX / OpenJFX](/ru/migrate/java/javafx/index.md)
- [Джексон](/ru/migrate/java/jackson/index.md)
- [JDBC](/ru/migrate/java/jdbc/index.md)
- [Комната](/ru/migrate/java/room/index.md)
- [Свинг / AWT](/ru/migrate/java/swing/index.md)
- [WorkManager](/ru/migrate/java/workmanager/index.md)
