# Эги - FFCrate

Перенесите панель egui в сцену с явными действиями и стабильными ключами элементов.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Ui::vertical, ui.label, response.clicked` | Node, Scene::view и Scene::update |
| `Id, Memory, persistent state` | Scope::use_state и стабильные ключи |
| `CentralPanel, Grid, ScrollArea` | `View, ScrollView, ffcrate-table` |
| `Painter, Shape, paint callback` | `Vector/Canvas, ffcrate-graphics` |
| `eframe::App, winit Window, EventLoop` | desktop::Application и WindowSpec |

## Как перенести

Перенесите один экран на тех же входных данных.

### Кадровое построение и явные узлы

Покажите текущее число. Add увеличивает его, Reset возвращает к нулю. Значение хранит сам экран.

```rust
fn counter(ui: &mut egui::Ui, count: &mut u32) {
    ui.label(format!("Count {count}"));
    if ui.button("Add").clicked() { *count = count.saturating_add(1); }
    if ui.button("Reset").clicked() { *count = 0; }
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

### Состояние и идентификаторы

Выделите состояние инструмента и постоянные параметры. Временное значение храните в Scope. Снимки для восстановления сохраняйте в собственном формате.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Что проверить**

Продублируйте панель и проверьте независимое состояние экземпляров.

[Документация к примеру](/ru/libraries/hooks/#api)

### Panel, ScrollArea и таблица

Перенесите границы панелей, высоту строки и состояние сортировки. Большие таблицы оценивайте по видимым строкам и работе прокрутки.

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

Смените ширину окна и отсортируйте таблицу при активном фильтре.

[Документация к примеру](/ru/libraries/table/)

### Рисование и собственная область

Иконку и статическую геометрию переведите отдельно от GPU-прохода. Если callback отрисовывает текстуры wgpu, оформите хостовую поверхность с явным жизненным циклом.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**Что проверить**

Сравните масштабы DPI и отделите стоимость рисования от расчёта данных.

[Документация к примеру](/ru/components/icon/)

### Встраивание, окна и события

Установите владельца event loop, источника DPI и состояния окна. На другом оконном хосте проверьте платформенную поддержку перед заменой.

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

Сверните, восстановите и откройте второе окно с корректным именем и фокусом.

[Документация к примеру](/ru/libraries/desktop/)

32 637 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/emilk/egui)

## Сравнение с FFCrate

### Жизненный цикл интерфейса

#### `egui`

egui строит UI в immediate mode и связывает внутреннюю память виджета с его Id.

[Документация](https://github.com/emilk/egui)

#### FFCrate

FFCrate организует ключи, редактируемое состояние и lifecycle в удерживаемом дереве. Например, у редактора сохраняются состояние и фокус при переносе через Portal.

[Документация FFCrate](/ru/components/portal/)

### Интерфейс браузера

#### `egui`

egui использует eframe для запуска приложения в native или web-окружении.

[Документация](https://docs.rs/eframe/latest/eframe/)

#### FFCrate

FFCrate может выдавать семантический HTML, гидратировать DOM и использовать браузерные формы. Один каталог историй связывает конкретные сцены с нативным хостом.

[Документация FFCrate](/ru/libraries/web/)

## Исходное поведение

Найдите все источники Id, зависимость от frame input, ручные paint-вызовы, egui::Memory и прослушивание Ctrl/Command.

## Перенос представления

Перепишите CentralPanel и SidePanel как устойчивые View/CollapsibleSidebar, галереи как FlashList. Для рисования разберите форму, обрезку, координаты и hit test по слоям Canvas.

## Данные и хост

Сохраните сериализуемые данные и вынесите redraw-нагрузку в независимый event sink. Не храните доменную модель внутри временного response или текущего индекса строки.

## Сравнение двух версий

Сравните клавиатуру, DPI и окно при перекладке, панорамирование большого графика и восстановление сохранённых данных после обновления.

[Документация](https://github.com/emilk/egui)

## Библиотеки и инструменты

- [вгпу](/ru/migrate/egui/wgpu/index.md)
- [винить](/ru/migrate/egui/winit/index.md)
- [embedded-graphics](/ru/migrate/egui/embedded-graphics/index.md)
- [Рив](/ru/migrate/egui/rive/index.md)
- [egui_plot](/ru/migrate/egui/egui-plot/index.md)
- [каркас](/ru/migrate/egui/eframe/index.md)
- [egui_extras](/ru/migrate/egui/egui-extras/index.md)
- [Embedded Slint / встроенная графика](/ru/migrate/egui/embedded/index.md)
