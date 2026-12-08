# Хуки

Храните состояние компонента, запускайте эффекты, читайте контекст и подписывайтесь на внешние хранилища внутри сцены.

Платформы — macOS · Windows · Web.

`ComponentScene` и `Scope` находят состояние по окну, ключу компонента и имени слота. `use_memo` повторяет вычисление при изменении зависимостей.

Эффекты выполняются после применения представления. В `use_sync_external_store` передайте снимок для SSR и функцию подписки для смонтированного компонента.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate --example counter
```

Нажмите Increment в счётчике. В истории Hooks можно также проверить контекст, императивные ссылки и внешнее хранилище.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! {
        <Column gap={10.0}>
            <Text text={status}/>
            <Button key={add} action={add} label="Add 40 items"/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! { <Button key={add} action={add} label={status}/> }
}
```

## Справочник хуков

Начните с коротких форм в `#[component]`. Объявляйте значения и действия в верхнеуровневых привязках `let name = hook(...)`. Имя переменной задаёт ключ. Записывайте `use_effect`, `use_imperative_handle` и `use_debug_value` отдельными выражениями верхнего уровня. Эффект и публикация императивного интерфейса получают по слоту на место вызова. Используйте именованные методы `cx` во вспомогательных функциях, для ключей элементов цикла, а также когда ключ должен пережить переименование или быть общим для нескольких вызовов. Монтируйте корневой компонент через `ComponentScene::new(1, component)`.

### Состояние и вычисления

#### `use_state`

Храните значение для конкретного экземпляра компонента, например счётчик или черновик.

Передайте инициализатор и читайте значение через `get`. В обработчике события используйте `update`, чтобы вычислить новое значение из последнего сохранённого.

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

Сохраните существующий ключ слота при переименовании переменной, которая уже хранит состояние.

```rust
let filter = cx.use_state("query", String::new);
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_state)

#### `use_derived`

Вычислите значение для текущей отрисовки, например итог корзины.

Замыкание выполняется при каждом вычислении компонента. Используйте его для чистых вычислений, результат которых не нужно кешировать.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn total(cx: &mut Scope<'_>) -> Node {
    let quantity = use_state(|| 3_u32);
    let total_cents = use_derived(|| *quantity.get() * 499);
    let total = format!("${}.{:02}", total_cents / 100, total_cents % 100);
    view! { <Text text={total} /> }
}
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_derived)

#### `use_memo`

Переиспользуйте результат затратного вычисления, например фильтрации списка, пока его входы не меняются.

Передайте все изменяющиеся входы как зависимости. Они сравниваются через `PartialEq`. Для поиска включите запрос и версию записей.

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

Дайте каждому вычислению свой ключ, если вспомогательная функция кэширует превью нескольких записей в одной области.

```rust
let preview = cx.use_memo(&format!("preview-{id}"), revision, build_preview);
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_memo)

### Эффекты и диагностика

#### `use_effect`

Подпишитесь на внешний источник или отправьте команду окну при монтировании компонента.

Настройка выполняется после применения дерева и при изменении зависимостей. Передайте `()`, чтобы привязать эффект к монтированию. Верните функцию очистки, чтобы снять подписку перед повторным запуском и при размонтировании. При SSR настройка пропускается.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

Передайте явный ключ, когда эффект создаёт вспомогательная функция. Дайте её повторным вызовам разные ключи, чтобы у каждого запуска была своя очистка.

```rust
cx.use_effect("focus-draft", (), move |commands| {
    field.focus(commands);
    None
});
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_effect)

#### `use_debug_value`

Покажите значение, например состояние соединения, в инспекторе компонентов.

Передайте замыкание, форматирующее значение. Оно вызывается в отладочной сборке.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn filter(cx: &mut Scope<'_>) -> Node {
    let active = use_state(|| false);
    let toggle = on_press(|event| {
        active.update(event, |previous| !previous);
    });
    let status = if *active.get() { "Open only" } else { "All" };
    use_debug_value(|| status.to_owned());
    view! { <Button action={toggle} label={status} /> }
}
```

Задайте подпись, когда в инспекторе нужно различать несколько отладочных значений.

```rust
cx.use_debug_value("Task filter", || status.to_owned());
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value)

### Ссылки на значения и элементы

#### `use_ref`

Храните изменяемые данные, от которых не зависит интерфейс, например маркер запроса.

Один слот экземпляра возвращает тот же `Rc<RefCell<T>>`. Запись через ссылку не планирует отрисовку. Освободите заимствование до следующего события.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn submit(cx: &mut Scope<'_>) -> Node {
    let attempts = use_ref(|| 0_u32);
    let action = on_press(|_| {
        let previous = *attempts.borrow();
        *attempts.borrow_mut() = previous.saturating_add(1);
    });
    view! { <Button action={action} label="Submit" /> }
}
```

Дайте каждой строке явный ключ, когда вспомогательная функция хранит отдельную ссылку для каждой строки.

```rust
let attempts = cx.use_ref(&format!("attempts-{row_id}"), || 0_u32);
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_ref)

#### `use_element_ref`

Установите фокус или выделите текст в поле по действию другого элемента.

Привяжите ссылку свойством JSX `reference`. Отправьте команду из обработчика или эффекта после применения дерева. Узел должен поддерживать действие и быть смонтирован в том же окне.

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

Используйте стабильный ключ элемента, когда цикл создаёт цель фокуса для каждой строки в одной области.

```rust
let field = cx.use_element_ref(&format!("order-code-{row_id}"));
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_element_ref)

#### `use_imperative_ref`

Создайте в родителе типизированную ссылку на команды, открытые дочерним компонентом.

Передайте ссылку дочернему компоненту. До публикации команд и после размонтирования `current()` вернёт `None`.

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

Дайте ссылкам имена, когда вспомогательная функция родителя создаёт несколько дочерних интерфейсов в одной области.

```rust
let editor_ref = cx.use_imperative_ref::<EditorCommands>(&format!("editor-{row_id}"));
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_ref)

#### `use_imperative_handle`

Откройте родителю отдельные операции дочернего компонента, например установку фокуса в редактор.

Дочерний компонент создаёт набор команд после применения дерева. При изменении зависимости набор заменяется, при размонтировании ссылка очищается.

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

Задайте ключ публикации, когда создаёте интерфейс во вспомогательной функции без `#[component]`.

```rust
cx.use_imperative_handle("editor-commands", output, input, move || EditorCommands { input });
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_handle)

### События

#### `on_press`

Обработайте активацию кнопки или другого нажимаемого элемента.

Передайте возвращённый ID в свойство `action` элемента. При обработке события замыкание получает `HookEvent` с действием, моделью и командами хоста.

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

Сохраните ключ действия, если другой вызов уже использует его для обращения к этому обработчику.

```rust
let add = cx.on_press("increment", |event| count.update(event, |n| n.saturating_add(1)));
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_press)

#### `on`

Обработайте выбранный вид события, например изменение поля ввода.

Передайте возвращённый ID в свойство `action` элемента. Обработчик запускается при совпадении ID и `ActionKind`.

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

Используйте общий явный ключ, когда один элемент отправляет разные виды событий разным обработчикам.

```rust
let edit = cx.on("search", ActionKind::Change, update_query);
cx.on("search", ActionKind::Submit, submit_query);
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on)

### Контекст, сервисы и хранилища

#### `use_context`

Прочитайте общее значение в поддереве, например настройки экрана.

В `Context<T>` задаются имя, тип и значение по умолчанию. Поддерево получает значение от ближайшего провайдера.

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_context)

#### `provide_context`

Задайте значение контекста для экрана или отдельного поддерева.

Постройте дочерние элементы внутри замыкания провайдера. При обработке событий сохраните ту же вложенность, чтобы обработчики получили тот же контекст.

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_context)

#### `use_service`

Получите зависимость по типу, например источник данных экрана.

Ближайшее переопределение имеет приоритет над настройкой приложения. Обработайте `MissingService` на уровне экрана, чтобы пользователь увидел причину сбоя.

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_service)

#### `provide_services`

Подставьте локальную реализацию, например тестовый источник данных экрана.

Зарегистрируйте переопределение через `Services::insert` и постройте дочерние элементы внутри этой области. Остальные сервисы будут взяты из родительской области.

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_services)

#### `use_sync_external_store`

Обновляйте компонент по данным хранилища, которое может изменяться вне сцены.

Передайте идентификатор хранилища, подписку с отменой и функции чтения клиентского и серверного снимков. После записи вызовите `StoreSignal::notify`. Первая отрисовка при гидратации использует серверный снимок.

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

Дайте каждой подписке из вспомогательной функции свой ключ слота. Передайте отдельный идентификатор хранилища для смены подписки при изменении источника.

```rust
let revision = cx.use_sync_external_store(
    "orders-feed", store_id, subscribe, snapshot, server_snapshot,
);
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_sync_external_store)

### Метрики окна

#### `use_safe_area`

Прочитайте оставшиеся безопасные отступы, например у выреза экрана. Включите фичу `safe-area`.

До первого измерения возможно `None`. Примените оставшиеся отступы один раз. Перекрытие клавиатурой хост измеряет отдельно.

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_safe_area)

#### `use_dimensions`

Выберите раскладку по измеренным размерам окна, например компактную при ширине меньше 700 px.

Используйте `content()` для области сцены и `window()` для всего окна. Фича `viewport` включает API размеров и ориентации.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_dimensions)

#### `use_orientation`

Прочитайте ориентацию интерфейса и физическое положение устройства.

Блокировка поворота может удерживать `screen` в портретной ориентации, когда `device` уже в альбомной. До первого измерения обработайте `None`.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn orientation_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = cx.use_orientation().map_or_else(
        || "Orientation unavailable".into(),
        |value| format!("Screen {:?}", value.screen),
    );
    ffcrate::view! { <Text text={status} /> }
}
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_orientation)

#### `use_viewport`

Получите размеры окна, ориентацию и безопасные отступы из одного измерения хоста.

Используйте снимок, если раскладка при повороте зависит от нескольких значений. `snapshot.safe_area()` возвращает отступы той же ревизии.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_viewport)

### Фоновые задачи

#### `use_worklet`

Свяжите компонент с именованной фоновой программой, зарегистрированной в хосте.

Хук возвращает дескриптор программы. В обработчике события вызовите `spawn`, чтобы создать поток, и `run`, чтобы передать ему задачу. Перед запуском примера [Register the background program](/ru/libraries/worklets/).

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

Задайте понятное имя потока, чтобы найти его в диагностике или сохранить ID потока при переименовании локальной переменной.

```rust
let worker = cx.use_worklet("Order export", PROGRAM);
```

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet)

#### `on_worklet`

Обновляйте интерфейс по сообщениям воркера о ходе, завершении или ошибке задачи.

Читайте состояние из `event.action.kind`, а данные из `event.action.value`. Обработайте отмену и сбой. Если задачи могут выполняться одновременно, добавьте их идентификаторы в сообщения.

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

[Сигнатура в Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet)

## Ограничения

- Эффекты требуют хоста, который вызывает commit. При рендере серверного HTML побочные эффекты не запускаются.
