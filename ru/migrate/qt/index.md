# Qt / QML → FFCrate

Зафиксируйте модель, сортировку и выбор в одном представлении Qt перед переносом в JSX.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Item, property, signal, Connections` | Node, State и Action |
| `anchors, RowLayout, ColumnLayout` | View, flex, grid и ограничения |
| `QAbstractItemModel, dataChanged, QML delegate` | ffcrate-table, ID строки, видимые записи |
| `QThread, queued signal, Job` | Worklet, Хост и typed messages |
| `Qt Multimedia, QWindow, platform plugin` | системные пакеты, WindowSpec, host capabilities |

## Как перенести

Перенесите один экран на тех же входных данных.

### Дерево QML, properties и signals

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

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

**Что проверить**

Переключите флаг и проверьте, что ключ самой строки сохраняется.

### Anchors, layouts и представления

Отделите привязки позиции от поперечного растяжения, размеров и отступов. Сложные anchors пересоберите по группам.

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

**Что проверить**

Измените размеры окна и включите масштабирование.

[Документация к примеру](/ru/libraries/layout/)

### Модели таблиц и делегаты

Разведите данные строки, представление ячейки и уведомление об изменении. Передайте сортировку и фильтр в тестируемую часть.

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

Обновите одного поставщика, не теряя активную строку и фильтр.

[Документация к примеру](/ru/libraries/table/)

### Потоки и queued connection

Код вычисления принимает владеющие данные. Отметьте, какие объекты остаются на GUI-потоке, и когда завершается producer.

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

Подтвердите возможность отмены и закрытия окна во время обработки.

[Документация к примеру](/ru/libraries/hooks/#api)

### Системные модули, окна и целевые ОС

Составьте матрицу целевых ОС и операций. Сначала проверьте реальные хосты для рендера, клавиатуры и мультимедиа.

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

**Что проверить**

Прогоните одну сцену на каждом заявленном хосте, включая недоступные возможности.

3 134 звёзд GitHub · Qt Base на 2026-12-04. [Источник показателя](https://github.com/qt/qtbase)

## Сравнение с FFCrate

### Раскладка и модель

#### `Qt / QML`

Qt Quick связывает QML bindings и C++/QObject модели. Qt Widgets использует свои контролы и модели.

[Документация](https://doc.qt.io/qt-6/qtquick-index.html)

#### FFCrate

В FFCrate Rust-узлы и Action связывают представление с типизированной моделью напрямую. Ту же Scene можно опубликовать на нативном хосте и в семантическом DOM.

[Документация FFCrate](/ru/libraries/core/)

### Таблица и отчёт

#### `Qt / QML`

Qt Model/View связывает модель, представление и делегаты ячеек.

[Документация](https://doc.qt.io/qt-6/model-view-programming.html)

#### FFCrate

FFCrate Table принимает типизированные колонки и устойчивые ключи строк. Период, фильтр и выбор можно проверять отдельными сценариями в общей сцене.

[Документация FFCrate](/ru/libraries/table/)

## Исходное поведение

Инвентаризируйте QObject lifetime, QAbstractItemModel, QML bindings, Qt Quick Scene Graph и модули C++. Укажите, где требуется Linux/embedded.

## Перенос представления

Замените QML Items и QWidget на View/Node. Signals/slots сопоставьте Action и снимкам, визуальные состояния — стилям и Transition. Оставьте существующему хосту специализированную поверхность на переходном этапе.

## Данные и хост

Сохраните конфигурацию и схему SQLite. Для библиотек C++ используйте собственную узкую границу C ABI в принимающем приложении и типизированные сообщения.

## Сравнение двух версий

Сравните сортировку и делегаты, hotkeys, системный IME, скринридер и работающую платформу до удаления прежнего хоста.

[Документация](https://doc.qt.io/qt-6/qtqml-index.html)

## Библиотеки и инструменты

- [GStreamer](/ru/migrate/qt/gstreamer/index.md)
- [Qt Quick / QML](/ru/migrate/qt/qt-quick/index.md)
- [Qt Мультимедиа](/ru/migrate/qt/qt-multimedia/index.md)
- [Embedded Slint / встроенная графика](/ru/migrate/qt/embedded/index.md)
- [Qt Графики](/ru/migrate/qt/qt-graphs/index.md)
- [Модель Qt/View](/ru/migrate/qt/qt-model-view/index.md)
- [Qt SQL](/ru/migrate/qt/qt-sql/index.md)
- [Wayland/Linux десктоп](/ru/migrate/qt/wayland/index.md)
