# Свинг / AWT → FFCrate

UI-тулкит · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `JFrame, JPanel, JButton, ActionListener` | `WindowSpec, Node, Button, Action` |
| `JTable, TableModel, TableRowSorter` | ffcrate-table, ID строки и общий фильтр |

## Как перенести

Замените JFrame/JPanel и layout managers на Application и View. Сохраните ход ActionListener, TableModel и DocumentListener, а I/O оставьте вне UI loop.

### JFrame, панели и события

Сохраните action command и поведение размеров. Чистый обработчик модели работает отдельно от построения узлов.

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

**Что проверить**

Проверьте короткое нажатие, Enter и изменённый текст после события.

### Таблица, renderer, sorter

Перенесите sorting и selection, затем редакторы ячеек. Полученную позицию таблицы переводите в ID записи области данных.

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

Отсортируйте таблицу и выполните операцию над выбранной строкой.

[Документация к примеру](/ru/libraries/table/)

## Проверка результата

Сравните редактирование таблицы, фокус, menu shortcut, файловый диалог и закрытие модального окна.

## Что поддерживается в FFCrate

Swing L&F, AWT peer и готовый Linux-хост не переносятся.

[Документация FFCrate](/ru/libraries/desktop/) · [Первоисточник](https://docs.oracle.com/javase/tutorial/uiswing/)
