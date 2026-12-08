# Qt Model/View — FFCrate

API и стандарты · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `QAbstractItemModel, QModelIndex, delegate` | таблица, ID и редактор ячейки |
| `QSortFilterProxyModel, dataChanged` | снимок видимых строк и use_memo |

## Как перенести

Привяжите persistent model index к ID, роли — к полям DTO. Делегаты представьте Node, фильтрацию и сортировку — вычислением производных строк.

### Модели, delegate и редактирование

Доступ к записи переведите с QModelIndex на ID модели, форматирование — в слой колонок.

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

Отсортируйте таблицу при активном выборе.

[Документация к примеру](/ru/libraries/table/)

### Сортировка, фильтры и изменение данных

Включите версию данных, сортировку и фильтр в зависимости. После обновления строки пересчитайте корректную проекцию.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Что проверить**

Измените значение, по которому сортируется строка.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте selections после reorder, контекстное меню, вставку строк и редактирование в отфильтрованном виде.

## Что поддерживается в FFCrate

ProxyModel и drag между моделями требуют собственных правил.

[Документация FFCrate](/ru/libraries/table/) · [Первоисточник](https://doc.qt.io/qt-6/model-view-programming.html)
