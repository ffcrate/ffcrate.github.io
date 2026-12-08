# Материал UI → FFCrate

Библиотека · Частичное покрытие

99 438 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/mui/material-ui)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Button, TextField, CircularProgress` | `Button, Field, Progress` |
| `createTheme, sx, palette` | Theme, ColorRole, классы |
| `MUI Dialog, Popover, Menu` | `Dialog, Popover, ContextMenu` |
| `MUI X DataGrid, getRowId, sortModel` | ffcrate-table, ID строки, фильтр |

## Как перенести

Перенесите theme tokens в семантические ColorRole и классы. Сопоставьте Button/TextField/Select/Dialog и выделите DataGrid, DatePicker или ComboBox в отдельные контракты.

### Button, TextField и индикаторы

Сопоставьте size, variant, label, disabled и правила error. Для ввода сохраняйте draft/value и проверку при отправке.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Что проверить**

Сверьте ReadOnly, Required, Error и доступный фокус.

### ThemeProvider и варианты

Перенесите токены и приоритеты переопределений. sx с CSS-селекторами выразите вариантами компонентов.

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

**Что проверить**

Переключите обе темы, проверьте disabled и высокий контраст.

[Документация к примеру](/ru/libraries/theme/)

### Dialog, Menu, Popover и фокус

Явно задайте причинный переход закрытия и возврат фокуса. Подтвердите порядок слоёв в nested menu.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Что проверить**

Откройте диалог клавиатурой, закройте Escape и верните фокус.

[Документация к примеру](/ru/components/dialog/)

### Data Grid и выбор строк

Перенесите схему колонок, sort model и фильтр в состояние. Проверьте ячейки редактирования и виртуализацию на реальном объёме.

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

Примените период и сортировку, затем отредактируйте выбранную строку.

[Документация к примеру](/ru/libraries/table/)

## Проверка результата

Проверьте состояния disabled, focus, required/error, плотность и локализованное форматирование в обеих темах.

## Что поддерживается в FFCrate

Компоненты есть по назначению, варианты, пакет MUI X, виртуализация и вложенные взаимодействия проверяются отдельно.

[Документация FFCrate](/ru/libraries/controls/) · [Первоисточник](https://mui.com/material-ui/getting-started/)
