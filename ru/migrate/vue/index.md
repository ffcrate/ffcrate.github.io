# Вуэ? FFCrate

Перенесите шаблон, вычисляемые значения и наблюдатели Vue-компонента в сцену и подписки.

## Примеры переноса

- [Фильтрация списка](/ru/migrate/vue/filtered-list/index.md)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `SFC, defineProps, v-if, v-for, slot` | Rust-функция, view!, Node::children |
| `ref(), reactive(), computed()` | `use_state, use_derived, use_memo` |
| `watch, watchEffect, onMounted` | use_effect, обработчик действия |
| `v-model, defineEmits` | `Field, Change, State::set` |
| `provide/inject, Pinia` | Context<T>, Services, внешний store |
| `Vue Router, RouterView, route.params` | `file_routes!, render_layouts, recognize` |
| `Transition, Teleport, template refs` | `Transition, Portal, ElementRef` |

## Как перенести

Перенесите один экран на тех же входных данных.

### Шаблоны, props и slots

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```vue
<script setup lang="ts">
defineProps<{ title: string; urgent: boolean }>();
</script>
<template>
  <div style="display: flex; align-items: center; gap: 8px">
    <span>{{ title }}</span>
    <span v-if="urgent">Urgent</span>
  </div>
</template>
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

### ref, reactive и computed

Разберите прокси-объекты на явные значения. Производные данные пересчитываются по наблюдаемым входам, для мемоизации передайте сравниваемые зависимости.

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

Меняйте запрос и внешний список порознь, чтобы проверить актуальность результата.

[Документация к примеру](/ru/libraries/hooks/#api)

### Наблюдатели и lifecycle

Отделите наблюдения, нужные для синхронизации, от изменения модели по событию. Укажите зависимости и cleanup явно. Vue flush timing переносится на соответствующую границу commit хоста.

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

Переключите вход дважды и убедитесь, что предыдущая подписка снялась.

[Документация к примеру](/ru/libraries/hooks/#api)

### Двусторонний ввод и emits

Задайте value из состояния и запишите Change в тот же источник. Публичное событие ребёнка выразите идентификатором действия или типизированным входом обработчика.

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

Наберите текст, обновите значение из модели, проверьте сброс и ошибку.

### Области состояния и внедрение

Для реактивного вида используйте Context или подписку на снимок. Внедряйте сервисы через типизированную область и сохраняйте одинаковую границу при render и dispatch.

`context.rs`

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

**Что проверить**

Откройте две вложенные области и сравните, какая из них отдаёт значение.

[Документация к примеру](/ru/libraries/hooks/#api)

### RouterView и параметры

Снимите имена и динамические сегменты до переноса. Guards и асинхронные загрузки переносите как переходы, каждый со своим проверяемым состоянием.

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

Проверьте прямой вход, недопустимый ID, Back и редирект.

### Transition, Teleport и DOM refs

Обозначьте слои и переходы появления. Перенос одного узла требует совпадения GlobalId, а фокус направляется в ElementRef.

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

Откройте форму через Teleport-эквивалент и проверьте фокус и черновик.

[Документация к примеру](/ru/libraries/layers/)

55 275 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/vuejs/core)

## Сравнение с FFCrate

### Шаблоны и состояние

#### `Vue`

SFC Vue собирает шаблон, скрипт и стили компонента. Реактивные ссылки участвуют в вычислениях и подписках.

[Документация](https://vuejs.org/guide/scaling-up/sfc.html)

#### FFCrate

FFCrate собирает разметку и события в Rust-функции. Состояние можно выразить хуками или явной сценой с типизированным входом для desktop и Web.

[Документация FFCrate](/ru/libraries/hooks/)

### Тема и раскладка

#### `Vue`

Vue применяет атрибуты, class и scoped CSS внутри SFC.

[Документация](https://vuejs.org/guide/essentials/class-and-style.html)

#### FFCrate

Семантические роли и проверяемые Rust-классы FFCrate задают общую палитру и раскладку. Нативный и браузерный хосты читают одни проектные токены.

[Документация FFCrate](/ru/guides/styling/)

## Исходное поведение

Выберите компонент с v-model, слотами, computed и watcher. Снимите порядок вызовов и проверьте, где watcher выполняет ввод-вывод.

## Перенос представления

Замените разметку SFC на view! или Node. Слоты станут именованными аргументами или Node, v-model — событием и значением модели, computed — Rust-функцией или use_memo.

## Данные и хост

Закрепите владение состоянием в модели, переместите подписки в use_effect с очисткой. Замените scoped CSS темой и явными стилями. Отделите Vue Router и Pinia по их контрактам.

## Сравнение двух версий

Проверьте повторное монтирование, уничтожение подписок, редактирование через IME, route guards и прямой переход на вложенный URL.

[Документация](https://vuejs.org/guide/introduction.html)

## Библиотеки и инструменты

- [Аксиос](/ru/migrate/vue/axios/index.md)
- [Вкусно](/ru/migrate/vue/vite/index.md)
- [Nuxt и Nitro](/ru/migrate/vue/nuxt/index.md)
- [Запрос TanStack](/ru/migrate/vue/tanstack-query/index.md)
- [Вуэтификация](/ru/migrate/vue/vuetify/index.md)
- [GSAP](/ru/migrate/vue/gsap/index.md)
- [Таблица TanStack](/ru/migrate/vue/tanstack-table/index.md)
- [VueUse](/ru/migrate/vue/vueuse/index.md)
- [Самый сильный](/ru/migrate/vue/vitest/index.md)
- [Пиния](/ru/migrate/vue/pinia/index.md)
- [PrimeVue](/ru/migrate/vue/primevue/index.md)
- [VeeValidate](/ru/migrate/vue/vee-validate/index.md)
- [Виртуальный TanStack](/ru/migrate/vue/tanstack-virtual/index.md)
- [Маршрутизатор Vue](/ru/migrate/vue/vue-router/index.md)
- [Vue I18n](/ru/migrate/vue/vue-i18n/index.md)
