# GTK FFCrate

Перенесите представление GTK и проверьте действия, фокус клавиатуры и выбор в списке.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `GtkBuilder, GtkWidget, GSignal` | `View, Rust Node, Action` |
| `GLib MainContext, Idle, GTask` | Worklet и очередь команд |
| `GListModel, GtkListItemFactory, SelectionModel` | VirtualRows, ключ записи |
| `AdwApplicationWindow, GtkSettings` | `WindowSpec, ColorRole, host adapter` |

## Как перенести

Перенесите один экран на тех же входных данных.

### Виджеты, свойства и сигналы

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```rust
use gtk4 as gtk;
use gtk::prelude::*;

fn order_row(title: &str, urgent: bool) -> gtk::Box {
    let row = gtk::Box::new(gtk::Orientation::Horizontal, 8);
    row.append(&gtk::Label::new(Some(title)));
    if urgent { row.append(&gtk::Label::new(Some("Urgent"))); }
    row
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

### MainContext и асинхронность

Сохраните срок жизни нативного адаптера на его цикле. Результат мост передаёт в сцену через выделенное событие.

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

Закройте окно до завершения задачи, проверьте отмену.

[Документация к примеру](/ru/libraries/hooks/#api)

### ListView, factories и selection

Идентичность списка задайте по записи. Раздельно перепишите фабрику строки и модель выбора.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Что проверить**

При сортировке выделена та же запись, а прокрутка остаётся в пределах нового диапазона.

[Документация к примеру](/ru/components/virtual-rows/)

### Libadwaita, темы и хосты

Перенесите токены и размеры, проверьте системный хост целевой платформы. Для необходимых Linux-интеграций запланируйте boundary и проверку event loop.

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

На поддерживаемом хосте переключите тему и повторите тест размеров окна.

[Документация к примеру](/ru/libraries/theme/)

1 719 звёзд GitHub · GTK mirror на 2026-12-04. [Источник показателя](https://github.com/GNOME/gtk)

## Сравнение с FFCrate

### События интерфейса

#### `GTK`

GTK использует свойства и сигналы GObject, layouts и системный цикл событий.

[Документация](https://docs.gtk.org/gtk4/)

#### FFCrate

FFCrate строит нативное окно или DOM из типизированных Rust-узлов. Системные задачи принадлежат хосту, а порядок действий экрана можно воспроизвести без ОС в Testkit.

[Документация FFCrate](/ru/libraries/core/)

### Адаптивные компоненты

#### `GTK`

libadwaita строит адаптивные GTK-экраны с заданными визуальными соглашениями.

[Документация](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)

#### FFCrate

FFCrate объединяет темы, layout и popup-слои в общих компонентах. Один набор токенов работает при переносе экрана с desktop на мобильный или браузерный хост.

[Документация FFCrate](/ru/libraries/theme/)

## Исходное поведение

Определите GObject properties, actions, .ui/.gresource, GLib main context и Wayland/X11/portal-зависимости.

## Перенос представления

Для пилота используйте поддерживаемый FFCrate хост, перепишите контейнеры, сигналы и ListModel. Web-пилот может сохранить GTK-продукт на Linux в ходе переноса.

## Данные и хост

Перепривяжите тяжелые подписки к событиям владельца. Сохраните системную регистрацию и настройки Linux у прежнего процесса, пока переносите экран.

## Сравнение двух версий

Сравните двустороннее редактирование, a11y для списка, file picker и работу при рестарте. На Linux зафиксируйте зависимые от хоста требования.

[Документация](https://docs.gtk.org/gtk4/)

## Библиотеки и инструменты

- [драматург](/ru/migrate/gtk/playwright/index.md)
- [SQLite](/ru/migrate/gtk/sqlite/index.md)
- [GStreamer](/ru/migrate/gtk/gstreamer/index.md)
- [gtk-rs](/ru/migrate/gtk/gtk-rs/index.md)
- [GLib/Объект](/ru/migrate/gtk/glib/index.md)
- [либадвайта](/ru/migrate/gtk/libadwaita/index.md)
- [Wayland/Linux десктоп](/ru/migrate/gtk/wayland/index.md)
