# Svelte / SvelteKit → FFCrate

Перенесите состояние и производные значения Svelte, затем проверьте маршрут, форму и загрузку данных из SvelteKit.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `$state, $derived, $effect` | `use_state, use_derived, use_effect` |
| `{#if}, {#each ... (id)}, {@render}` | view!, Node::children, фабрика потомка |
| `bind:value, onclick, component prop` | `Field, Change, HookEvent` |
| `writable, derived, setContext` | `StoreSignal, use_context` |
| `+page, +layout, load, form actions` | file_routes!, SSR, серверные API |
| `transition:, animate:flip` | `Motion, Hero, Presence` |

## Как перенести

Перенесите один экран на тех же входных данных.

### Реактивное состояние и derived

Передайте обеим версиям одно количество коробок. Текст вычисляется из этого числа.

```svelte
<script lang="ts">
  let { boxes }: { boxes: number } = $props();
  let pieces = $derived(boxes * 12);
</script>
<p>{pieces} pieces</p>
```

`pieces.rs`

```rust
fn pieces(boxes: u32) -> ffcrate::Node {
    ffcrate::view! { <Text text={format!("{} pieces", boxes * 12)}/> }
}
```

**Что проверить**

Передайте 6, затем 7 коробок. Проверьте вывод 72 и 84 штук.

### Условия, keyed each и snippets

Опишите ветви обычным Rust и сохраните ключ каждого элемента. Snippet передавайте как функцию, когда ребёнка нужно построить позже.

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

Вставьте и переставьте ряд, проверьте его текущий текст и ключ.

### bind:value и события

Двустороннюю связь замените value из модели и обработчиком Change. Изменения родителя должны приводить к тому же тексту, что и ввод пользователя.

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

Проверьте обновление поля после программного сброса.

### Магазины и контексты

Опишите форму снимка и цикл подписки. Для лексической области используйте Context, для общего источника — внешний store.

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

Два потребителя видят одну ревизию, удалённый потребитель перестаёт получать обновления.

[Документация к примеру](/ru/libraries/hooks/#api)

### Load, actions и маршрутизация

Перенесите file routes и статусы HTTP. Form actions оставьте серверным обработчиком, а клиенту предоставьте контракт результата и ошибок.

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

Проверьте прямой вход, Back и повтор формы после 422.

### Переходы и локальные анимации

Разведите переход появления, перемещение между позами и перестановку списка. Сохраните режим reduced motion и управляемую длительность.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**Что проверить**

Сравните быстрое разворачивание, реверс и порядок элементов.

[Документация к примеру](/ru/libraries/animation/)

90 200 звёзд GitHub · Svelte на 2026-12-04. [Источник показателя](https://github.com/sveltejs/svelte)

## Сравнение с FFCrate

### Локальная реактивность

#### `Svelte / SvelteKit`

Svelte использует runes для состояния, вычислений и эффектов компонента.

[Документация](https://svelte.dev/docs/svelte/what-are-runes)

#### FFCrate

FFCrate предлагает Rust-хуки с типами и режим Scene с явным обновлением. Те же события можно выполнять в Testkit и в системном окне.

[Документация FFCrate](/ru/libraries/hooks/)

### Серверный вывод

#### `Svelte / SvelteKit`

SvelteKit связывает layout, данные страницы и маршруты для SSR.

[Документация](https://svelte.dev/docs/kit/introduction)

#### FFCrate

FFCrate использует общую Rust-сцену для HTML, DOM/Wasm и нативных приложений. Статический веб-экспорт включает офлайн-запуск.

[Документация FFCrate](/ru/guides/web/)

## Исходное поведение

Определите props, snippets и bindings, $state/$derived/$effect, load и page actions. Измерьте форму при submit с JS и без него.

## Перенос представления

Сопоставьте $state с моделью или use_state, derived — с use_memo, эффект — с use_effect после коммита. Слоты выразите входными Node, переходы — Motion.

## Данные и хост

Оставьте +page.server и form actions в прежнем сервере. Передайте typed data в SSR и маршрутизатор. Восстановите native form semantics и политику редиректа.

## Сравнение двух версий

Сверьте двойную отправку формы, проброс ошибки, отношения focus/closing и HTML до гидратации.

[Документация](https://svelte.dev/docs/kit/introduction)

## Библиотеки и инструменты

- [драматург](/ru/migrate/svelte/playwright/index.md)
- [Tailwind CSS](/ru/migrate/svelte/tailwind/index.md)
- [Вкусно](/ru/migrate/svelte/vite/index.md)
- [GSAP](/ru/migrate/svelte/gsap/index.md)
- [SvelteKit](/ru/migrate/svelte/sveltekit/index.md)
- [Самый сильный](/ru/migrate/svelte/vitest/index.md)
- [svelte-i18n](/ru/migrate/svelte/svelte-i18n/index.md)
