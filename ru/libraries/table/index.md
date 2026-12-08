# Таблицы

Задайте типы колонок на Rust, сортируйте записи, выбирайте строки и фильтруйте по диапазону дат с включёнными границами.

Платформы — macOS · Windows · Web.

Задайте ширину и представление ячейки в `Column<T>`. Для сортируемой колонки добавьте компаратор. `DateRange` включает обе границы периода.

Храните сортировку и идентификаторы выбранных записей в модели. Таблица монтирует диапазон строк и оставляет заголовок на экране.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Установите диапазон дат и сортируйте столбец в таблице Активности. Подсчет строк следует за фильтром.

## JSX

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

## использование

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
            <Button key={filter} action={filter} label={caption}/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

## Rust API

### Столбцы и таблица

- [`Column`](/api/rust/ffcrate_table/struct.Column.html) — Описывает ячейку, ширину и, при необходимости, компаратор.
- [`Table::period`](/api/rust/ffcrate_table/struct.Table.html#method.period) — Исключает строки за календарными пределами.
- [`Table::selection`](/api/rust/ffcrate_table/struct.Table.html#method.selection) — Подключает выбор по сохранённому набору ID.
- [`Sort::toggle`](/api/rust/ffcrate_table/struct.Sort.html#method.toggle) — Переключает направление выбранной колонки.

### Календарные значения

- [`Date`](/api/rust/ffcrate_table/struct.Date.html) — Календарная дата с проверкой допустимости.
- [`DateRange::parse`](/api/rust/ffcrate_table/struct.DateRange.html#method.parse) — Читает две границы в формате ГГГГ-ММ-ДД.
- [`RangeError`](/api/rust/ffcrate_table/enum.RangeError.html) — Ошибки разбора и порядка границ.

## Ограничения

- Сортировку и выбранные ID хранит приложение. При фильтрации выбирайте, нужно ли сохранять выбор скрытых строк.
