# Table

Показывайте записи в типизированных колонках с сортировкой, выбором строк и фильтром по датам.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/table/) · [Встроенный пример](/playground/embed/components/table/)

Используемые библиотеки — ffcrate-table.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_table::{Column, Table};

#[component]
fn example(cx: &mut Scope<'_>, columns: &[Column<(u64, String)>], rows: &[(u64, String)]) -> Node {
    let key = cx.action("results");
    view! { <Table key={key} label="Activity" columns={columns} rows={rows} row_id={|row| row.0}/> }
}
```

## Пример

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Sort, Table};

#[component]
fn table(cx: &mut Scope<'_>) -> Node {
    let sorting = knob(cx, "table", "sort").to_owned();
    let count = knob(cx, "table", "rows").parse::<u64>().unwrap_or(6);
    let ascending = use_state(|| true);
    let observed = use_state(String::new);
    let direction = if *observed.get() == sorting {
        *ascending.get()
    } else {
        sorting != "desc"
    };
    let reorder = on_press(|e| {
        observed.set(e, sorting.clone());
        ascending.set(e, !direction);
    });
    let data: Vec<_> = (1..=count)
        .map(|id| (id, (720 + id * 233 % 524) as i32))
        .collect();
    let columns = [
        Column::new(
            "project",
            "Project",
            Track::Pixels(76.0),
            |row: &(u64, i32)| {
                view! { <Text text={format!("№{}", row.0)}/> }
            },
        ),
        Column::new("run", "Completed", Track::Fr(1.0), |row: &(u64, i32)| {
            view! { <Text text={row.1.to_string()}/> }
        })
        .sortable(reorder, |a, b| a.1.cmp(&b.1)),
    ];
    let sort = Sort {
        column: "run",
        ascending: direction,
    };
    view! {
        <Table key={15} label="Projects" columns={&columns} rows={&data}
               row_id={|row| row.0} height={130.0} sort={Some(sort)}/>
    }
}
```

## Методы

- `new` (`key, name, &[Column<T>], &[T], fn(&T) → u64`) — Использует данные и идентификаторы, принадлежащие сцене.
- `sort` (`Option<Sort>`) — Активная колонка и направление сортировки.
- `period` (`(DateRange, fn(&T) → Date)`) — Оставляет строки, попадающие в пределы периода.
- `selection` (`(u64, &BTreeSet<u64>)`) — Сообщает ID выбранной строки через ItemPress.
- `height` (`f32`) — Высота прокручиваемой части таблицы.

### Колонки и сортировка

`Column::new` связывает заголовок, трек ширины и функцию, которая строит ячейку из `&T`. Объявите компаратор через `sortable` и сохраните новое значение `Sort` в `Scene::update`.

### Период и выбор строк

Фильтр задаётся включительным диапазоном дат. Обновляйте `DateRange` после проверки полей, передавайте в `period` функцию получения даты из строки и выводите `matching_rows` рядом с фильтром. Храните выбранные ID отдельно от отображаемого порядка.

### Проверьте в примере

Установите диапазон дат, отсортируйте столбец и выберите строку. Измените порядок сортировки и проверьте, что выбрана одна и та же запись.

[Rust API](/api/rust/ffcrate_table/struct.Table.html)
