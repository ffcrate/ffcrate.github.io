# Скриншоты из игры FFCrate

Перенесите сообщения и обновление состояния. Замените дерево виджетов и сопоставьте задачи и подписки с возможностями хоста.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `application, view, update, Message` | `Scene::view, Scene::update, Action` |
| `Task::perform, Subscription` | Worklet, эффект с очисткой, StoreSignal |
| `Row, Column, Length::Fill, Theme` | View, flex, Basis, роли цветов |
| `text_input::Id, scrollable::Id` | ElementRef и команды узла |

## Как перенести

Перенесите один экран на тех же входных данных.

### Elm view/update и Message

Обе функции получают типизированное сообщение и изменяют переданный счётчик.

```rust
enum Message { Add, Reset }

fn update(count: &mut u32, message: Message) {
    match message {
        Message::Add => *count = count.saturating_add(1),
        Message::Reset => *count = 0,
    }
}
```

`counter_reducer.rs`

```rust
enum Message {
    Add,
    Reset,
}

fn update(count: &mut u32, message: Message) {
    *count = match message {
        Message::Add => count.saturating_add(1),
        Message::Reset => 0,
    };
}
```

**Что проверить**

Отправьте два события Add, затем Reset. В обеих версиях значения меняются на 1, 2 и 0.

### Task и Subscription

Задачу с одним результатом и долгую подписку переносите разными контрактами. События приходят в модель через ID и проверку актуальности.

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

Отмените вычисление, сравните прогресс и повторный запуск.

[Документация к примеру](/ru/libraries/hooks/#api)

### Widgets, length и настройки вида

Вычислите правило распределения места в каждой оси. Тему перенесите в семантические роли и проверяемые варианты.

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

Сравните короткий и длинный текст при одинаковом размере окна.

[Документация к примеру](/ru/libraries/layout/)

### Фокус, scroll и программные команды

Привяжите стабильное имя к полю. Для скролла сохраните offset отдельно от фокуса и восстановите после построения.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Что проверить**

Проверьте перенос фокуса кнопкой и возврат к позиции списка.

[Документация к примеру](/ru/libraries/hooks/#api)

32 200 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/iced-rs/iced)

## Сравнение с FFCrate

### Модель действий

#### `iced`

Iced связывает Message, update и view в Elm-подобном цикле приложения.

[Документация](https://book.iced.rs/)

#### FFCrate

FFCrate тоже позволяет оставить update явным, а независимую разметку построить из Node. Ту же модель можно подать в браузерный SSR без перезаписи событий.

[Документация FFCrate](/ru/libraries/core/)

### Поставка и примеры

#### `iced`

Iced запускает повторно используемые виджеты на desktop и Web с настройкой хоста.

[Документация](https://book.iced.rs/)

#### FFCrate

FFCrate поставляет каталог общих историй для desktop, мобильных хостов и браузера, а также собственные сборочные инструменты для Windows и macOS.

[Документация FFCrate](/ru/libraries/storybook/)

## Исходное поведение

Запишите пары Message → update, Subscription и Task. Выберите экран с Canvas и асинхронным результатом, имеющим конкурентные запросы.

## Перенос представления

Держите update Rust отдельно и вызовите его из Scene::update, дерево переведите в Node. Подписки и Tick подключите через события хоста. Ширину/длину преобразуйте в явные ограничения View.

## Данные и хост

Переведите Task в пакет работ, оставьте отмену и идемпотентность у владельца. Canvas-примитивы перенесите по операциям и проверьте выход GPU-шейдера.

## Сравнение двух версий

Сверьте state trace, закрытие окна с активной подпиской, поведение системного буфера обмена и порядок клавиатуры.

[Документация](https://book.iced.rs/)

## Библиотеки и инструменты

- [вгпу](/ru/migrate/iced/wgpu/index.md)
- [Друид / Пит](/ru/migrate/iced/druid/index.md)
- [винить](/ru/migrate/iced/winit/index.md)
- [iced_aw](/ru/migrate/iced/iced-aw/index.md)
- [ледяной холст](/ru/migrate/iced/iced-canvas/index.md)
