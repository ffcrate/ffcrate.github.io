# Инструментарий сообщества Windows FFCrate

Библиотека · Частичное покрытие

1 099 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/CommunityToolkit/Windows)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `AdaptiveGridView, WrapPanel, StaggeredPanel` | View, grid, wrap и viewport |
| `Behaviors, DataGrid, SettingsCard` | `Node, Action, ffcrate-table` |

## Как перенести

Выделите используемые layouts, behaviors и платформенные функции. Сопоставьте их с Node, typed actions и WindowCommand, сохранив нативную обвязку приложения.

### AdaptiveGridView, WrapPanel и layout

Перенесите минимальную ширину карточки и правила переносов. Сложную staggered-раскладку проверьте с разной высотой элементов.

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

При сужении окна карточки переходят на следующую строку.

[Документация к примеру](/ru/libraries/layout/)

### Behaviors и расширенные контролы

Действия поведения явно зарегистрируйте в сцене. Схему таблицы и выбор отделите от темы и Windows chrome.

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

Сравните сортировку и выполнение команды с клавиатуры.

[Документация к примеру](/ru/libraries/table/)

## Проверка результата

Проверьте Narrator, размеры при разных DPI и получение системных команд при нескольких окнах.

## Что поддерживается в FFCrate

Проверьте каждую используемую платформенную функцию в составе вашего Windows-хоста.

[Документация FFCrate](/ru/libraries/desktop/) · [Первоисточник](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/)
