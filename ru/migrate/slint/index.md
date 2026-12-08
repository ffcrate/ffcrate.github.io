# Слинт FFCrate

Перенесите свойства, колбэки и модель списка компонента Slint в сцену на Rust.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `export component, in property, callback` | view!, Rust-аргументы, Action |
| `VerticalLayout, HorizontalLayout, GridLayout` | `View::column, View::row, grid` |
| `property binding, for, ModelRc` | `use_memo, Node::children, VirtualRows` |
| `Window, invoke callback, event loop` | `WindowSpec, Scene::update` |
| `slint-interpreter, no_std board, platform` | Canvas host, аппаратный адаптер |

## Как перенести

Перенесите один экран на тех же входных данных.

### Компоненты, свойства и callbacks

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```slint
export component OrderRow inherits Rectangle {
    in property <string> title;
    in property <bool> urgent;

    HorizontalLayout {
        Text { text: root.title; }
        if root.urgent : Text { text: "Urgent"; }
    }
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

### Вертикальные и горизонтальные контейнеры

Перенесите spacing, padding, minimum-size и stretch, затем измерьте сетку на исходных разрешениях.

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

Проверьте ширину ячеек при малой ширине и увеличение размера шрифта.

[Документация к примеру](/ru/libraries/layout/)

### Binding, модель и повторители

Уберите скрытые вычисления из property binding, вычисляйте по явным входам. Для массива берите стабильный ключ из значения.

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

Модифицируйте элемент существующей модели, проверьте фильтр и позицию.

[Документация к примеру](/ru/libraries/hooks/#api)

### Окно и доставка событий

Отнесите события к конкретному окну и сохраните порядок обновления состояния. При встраивании в существующий цикл определите владельца команд.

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

Нажмите кнопку с двух окон и проверьте, где меняется состояние.

### Встроенный хост и прототипирование

Сначала подтвердите доступный хост, ввод и дисплей. Для нетипового контроллера зафиксируйте протокол и оставьте аппаратный рендер на старой стороне до проверки адаптера.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Что проверить**

Измерьте память и частоту кадров на плате и проверьте потерю тача.

24 812 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/slint-ui/slint)

## Сравнение с FFCrate

### Описание экрана

#### `Slint`

Slint описывает свойства, callbacks и визуальное дерево в .slint, соединяя их с кодом Rust или C++.

[Документация](https://docs.slint.dev/latest/docs/slint/)

#### FFCrate

FFCrate описывает дерево через Rust и view! с проверкой Rust-типов. Пользовательский виджет можно написать в том же файле, что и обработчик его состояния.

[Документация FFCrate](/ru/libraries/macros/)

### Нативный и браузерный вывод

#### `Slint`

Slint позволяет выбрать различные интерфейсы вывода, в том числе под embedded.

[Документация](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)

#### FFCrate

Нативные хосты FFCrate читают общее Canvas-дерево, а веб-хост проецирует семантику в DOM и экспортирует страницы из того же кода.

[Документация FFCrate](/ru/libraries/web/)

## Исходное поведение

Разберите компонент с public properties, callbacks, моделью StandardListView и state/transition. Снимите минимальный размер окна и платформенные сборки.

## Перенос представления

Соберите View/Node и виджеты, property binding перенесите в вычисляемое значение, callback — в Action. Объявите transition или Motion отдельно и сохраните ключи для динамических списков.

## Данные и хост

Общий Rust-домен подключите напрямую, замените окно и event loop. Для микроконтроллера подготовьте Canvas и адаптер ввода под конкретную плату.

## Сравнение двух версий

Сравните 1×/2× масштаб, порядок фокуса и счётчик фазы layout. Для MCU потребуйте замер RAM, размера бинаря и цикл обновления на плате.

[Документация](https://docs.slint.dev/latest/docs/slint/)

## Библиотеки и инструменты

- [embedded-graphics](/ru/migrate/slint/embedded-graphics/index.md)
- [Embedded Slint / встроенная графика](/ru/migrate/slint/embedded/index.md)
- [Умный переводчик](/ru/migrate/slint/slint-interpreter/index.md)
- [Модель Slint / ModelRc](/ru/migrate/slint/slint-model/index.md)
- [Wayland/Linux десктоп](/ru/migrate/slint/wayland/index.md)
