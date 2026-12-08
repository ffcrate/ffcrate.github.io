# Обсуждение FFCrate

Перенесите один экран с JSX и проверьте его состояние и навигацию на тех же сценариях.

## Примеры переноса

- [Поиск и фильтрация товаров](/ru/migrate/react/product-filter/index.md)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `JSX, props, children` | `view!, Node` |
| `className, CSS, flex, grid` | `View, classes!, ColorRole` |
| `useState, setState` | `Scope::use_state, State::update` |
| `useReducer, dispatch` | `Scene::update` |
| `useMemo, selectors` | `use_derived, use_memo` |
| `useEffect, useLayoutEffect` | `Scope::use_effect, WindowCommand` |
| `useRef, forwardRef, useImperativeHandle` | `use_ref, ElementRef, ImperativeRef` |
| `createContext, useSyncExternalStore` | `Context<T>, StoreSignal` |
| `map, key` | `Node::children, Scope::child, GlobalId` |
| `value, onChange, onSubmit` | `Field, ActionKind::Change` |
| `React Router, Outlet, navigate` | `file_routes!, recognize, NavigationStack` |
| `Suspense, lazy, Error Boundary` | `Suspense in view!, Resource, Result` |
| `createPortal, Dialog` | `Portal, Layer, Dialog, GlobalId` |

## Как перенести

Перенесите один экран на тех же входных данных.

### Свойства и дочерние элементы

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```tsx
export function OrderRow({ title, urgent }: { title: string; urgent: boolean }) {
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
      <span>{title}</span>
      {urgent && <span>Urgent</span>}
    </div>
  );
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

### От CSS к View и классам

Задайте flex или grid у View. Перенесите условные стили в свойства или классы. Поведение, которое зависело от CSS-селекторов, задайте явно.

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

Сузьте окно. Проверьте перенос текста и вид элементов в фокусе и в отключённом состоянии.

[Документация к примеру](/ru/libraries/layout/)

### Обновление состояния

Start at zero and render the count in the button. Update from the latest count on each press.

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(n => n + 1)}>Count {count}</button>;
}
```

`click_count.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count + 1));
    view! { <Button action={add} label={format!("Count {}", count.get())}/> }
}
```

**Что проверить**

Press twice quickly and verify Count 2.

### Действия и редьюсеры

Сопоставьте события с типизированными действиями. Меняйте состояние в `Scene::update` или вызывайте оттуда чистый редьюсер.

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

Проверьте Add, Reset и постороннее действие на одном и том же исходном состоянии.

### Производные значения и кеширование

Вычисляйте простые значения при построении узла. Для дорогих вычислений используйте `use_memo` и указывайте все меняющиеся входы в зависимостях.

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

Измените записи, сохранив строку поиска. Результат фильтрации должен обновиться.

[Документация к примеру](/ru/libraries/hooks/#api)

### Эффекты и очистка

Отправляйте запросы по нажатию из обработчика события. Подписывайтесь в `use_effect` и возвращайте функцию очистки. Для измерения раскладки используйте API хоста.

`use_effect.rs`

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

**Что проверить**

Откройте, закройте и снова откройте редактор. Фокус должен устанавливаться при монтировании, без повторных подписок. SSR не отправляет команду фокуса.

[Документация к примеру](/ru/libraries/hooks/#api)

### Ссылки и команды дочернего компонента

Храните изменяемое значение через `use_ref` и обращайтесь к смонтированному полю через `ElementRef`. Откройте команды ребёнка через `ImperativeRef`.

`imperative.rs`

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

**Что проверить**

Вызовите команду фокуса до и после монтирования ребёнка. Удалите ребёнка и убедитесь, что ссылка очистилась.

[Документация к примеру](/ru/libraries/hooks/#api)

### Контекст и внешние хранилища

Используйте `Context<T>` для общего значения в поддереве. Для изменяемого внешнего хранилища задайте подписку, её очистку, клиентский и серверный снимки.

`use_sync_external_store.rs`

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

**Что проверить**

Измените хранилище вне компонента. Компонент должен показать новое значение и сохранить своё состояние.

[Документация к примеру](/ru/libraries/hooks/#api)

### Условные элементы и ключи списка

Собирайте необязательные узлы и списки в Rust. Ключи строки и области компонента берите из ID записи. Используйте `GlobalId` при переносе смонтированного узла между родителями в одном окне.

**Что проверить**

Переставьте строки. Черновик и фокус должны остаться у той же записи.

### Управляемые поля и проверка ввода

Храните введённый текст как черновик. Преобразуйте его в отдельное значение и проверьте перед сохранением. Оставьте проверку в обработчике отправки, даже если кнопка отключается при ошибке.

```tsx
import { useState } from "react";

export function Amount() {
  const [draft, setDraft] = useState("");
  const [saved, setSaved] = useState(0);
  const amount = Number(draft);
  const valid = /^\+?\d+$/.test(draft.trim()) && amount > 0 && amount <= 4_294_967_295;
  return (
    <form onSubmit={event => {
      event.preventDefault();
      if (valid) setSaved(amount);
    }}>
      <label>Quantity <input value={draft} onChange={event => setDraft(event.target.value)} /></label>
      {!valid && <p>Enter a positive integer</p>}
      <button disabled={!valid}>Save</button>
      <p>Saved {saved}</p>
    </form>
  );
}
```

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

Попробуйте пустое поле, ноль, букву и 18. Должно сохраниться только число 18.

### URL, вложенные экраны и история

Сохраните публичные URL и разбирайте параметры при сопоставлении маршрута. Соберите таблицу маршрутов из файлов. Храните черновик визита в его записи стека и проверяйте доступ до открытия экрана.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Что проверить**

Откройте `/orders/1042/` напрямую. Для `/orders/bad/` проверьте экран с неверным ID. Вернитесь назад и убедитесь, что предыдущий черновик сохранился.

### Загрузка, ошибки и SSR

Задайте экран загрузки в fallback границы Suspense и прочитайте ресурс в дочернем узле. Показывайте ошибку запроса из результата. Настраивайте отложенную загрузку кода отдельно от загрузки данных.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Что проверить**

Проверьте задержанный ответ, успех и ошибку. Посмотрите исходный HTML сервера и сравните с интерфейсом после гидратации.

### Порталы и диалоги

Задайте слой и элемент, куда вернётся фокус после закрытия. Сохраните `GlobalId`, если редактор перемещается между строкой и диалогом в одном окне.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Что проверить**

Введите текст, перенесите редактор в диалог и закройте его. Проверьте черновик и фокус.

[Документация к примеру](/ru/libraries/layers/)

252 721 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/react/react)

## Сравнение с FFCrate

### Компоненты и целевые платформы

#### `React`

React описывает компоненты на JavaScript и TypeScript. React DOM связывает дерево с браузером.

[Документация](https://react.dev/learn)

#### FFCrate

Макрос view! собирает Node из Rust-компонентов. Общую Scene можно открыть в браузере или нативном окне, сохранив типы состояния и действий.

[Документация FFCrate](/ru/libraries/core/)

### Состояние и эффекты

#### `React`

React хранит локальное состояние хуков, а effects привязывает к коммиту и размонтированию.

[Документация](https://react.dev/reference/react/useEffect)

#### FFCrate

ComponentScene поддерживает состояние и эффекты. Scene позволяет явно выразить то же поведение через update, view и модель для детерминированных тестов.

[Документация FFCrate](/ru/libraries/hooks/)

### HTML и офлайн

#### `React`

React DOM может подготовить начальный HTML на сервере и подключить React к этому HTML в браузере через hydrateRoot.

[Документация](https://react.dev/reference/react-dom/server)

#### FFCrate

FFCrate генерирует HTML из сцены на Rust и подключает его к сессии Wasm. Экспорт Storybook включает service worker, который позволяет заново открывать публичные страницы без сети.

[Документация FFCrate](/ru/guides/web/)

## Исходное поведение

Возьмите один URL с загрузкой, формой и возвратом назад. Зафиксируйте HTML до гидратации, query-параметры, значения формы при возврате и запросы при размонтировании.

## Перенос представления

Перенесите JSX-компоненты в функции с разметкой view!. Разнесите события и рисование через Scene::update и Scene::view. Для локального состояния используйте ComponentScene и хуки с устойчивыми ключами.

## Данные и хост

Перенесите редьюсеры в Rust вместе с тестовыми данными. Для DOM-интеграций, токенов и кеша оставьте явные границы. Один маршрут можно переключить на уровне существующего сервера.

## Сравнение двух версий

Сверьте прямой URL, «Назад», фокус по Tab, ошибку формы, отмену запроса и гидратацию на одинаковых входных данных.

[Пример переноса экрана React с кодом](/ru/guides/migrate-react/)

[Документация](https://react.dev/learn/add-react-to-an-existing-project)

## Библиотеки и инструменты

- [Шадкн/уи](/ru/migrate/react/shadcn/index.md)
- [Аксиос](/ru/migrate/react/axios/index.md)
- [драматург](/ru/migrate/react/playwright/index.md)
- [Материал UI](/ru/migrate/react/mui/index.md)
- [Tailwind CSS](/ru/migrate/react/tailwind/index.md)
- [Storybook](/ru/migrate/react/storybook/index.md)
- [Зустанд](/ru/migrate/react/zustand/index.md)
- [Реакционный маршрутизатор](/ru/migrate/react/react-router/index.md)
- [Запрос TanStack](/ru/migrate/react/tanstack-query/index.md)
- [Форма React Hook](/ru/migrate/react/react-hook-form/index.md)
- [Зойд](/ru/migrate/react/zod/index.md)
- [Движение](/ru/migrate/react/motion/index.md)
- [GSAP](/ru/migrate/react/gsap/index.md)
- [Таблица TanStack](/ru/migrate/react/tanstack-table/index.md)
- [Клиент Apollo](/ru/migrate/react/apollo-client/index.md)
- [Радикс Примитивы](/ru/migrate/react/radix/index.md)
- [Библиотека для тестирования React](/ru/migrate/react/react-testing-library/index.md)
- [Инструменты Redux / RTK Query](/ru/migrate/react/redux-toolkit/index.md)
- [Виртуальный TanStack](/ru/migrate/react/tanstack-virtual/index.md)
