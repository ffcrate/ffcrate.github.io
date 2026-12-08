# Угловой FFCrate

Перенесите маршрут с формой и сохраните область жизни сервисов, которые выдаёт инжектор.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Component, @if, @for, ng-content` | view!, Rust-типы, дети Node |
| `signal, computed, effect` | `use_state, use_memo, use_effect` |
| `@Injectable, inject, providers` | `Services, use_service, provide_services` |
| `HttpClient, switchMap, AsyncPipe` | порт HTTP, ID запроса, внешние снимки |
| `FormControl, FormGroup, ControlValueAccessor` | Field, Rust-модель формы, ActionKind::Change |
| `RouterOutlet, CanActivate, Resolve` | file_routes!, LayoutMatch, проверка на границе |
| `Overlay, MatDialog, MAT_DIALOG_DATA` | `Dialog, Portal, Context` |

## Как перенести

Перенесите один экран на тех же входных данных.

### Компоненты, шаблон и projected content

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "order-row",
  template: `
    <div style="display: flex; align-items: center; gap: 8px">
      <span>{{ title() }}</span>
      @if (urgent()) { <span>Urgent</span> }
    </div>`,
})
export class OrderRow {
  readonly title = input.required<string>();
  readonly urgent = input.required<boolean>();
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

### Signals и вычисления

Angular отслеживает чтения signal. Для кеша FFCrate задайте зависимости явно; синхронизацию с ресурсом делайте в эффекте после commit.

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

Замените один вход и проверьте только нужный пересчёт.

[Документация к примеру](/ru/libraries/hooks/#api)

### Сервисы, инъекция и области

Сопоставьте токен инъекции с Rust-типом или трейтом. Внесите зависимости приложения один раз, переопределяйте тестовые в области сцены.

`services.rs`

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

**Что проверить**

Откройте две области с разными источниками заказов и сравните результаты.

[Документация к примеру](/ru/libraries/hooks/#api)

### Observable, HTTP и ответы

Перенесите зависимость от последнего запроса отдельно от отмены транспорта. Model принимает только совпадающий ID. Подписки и Dispose остаются обязанностью адаптера.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Что проверить**

Ответ на старый запрос должен прийти последним и оставить новый результат.

### Reactive forms и валидаторы

Держите dirty, touched и server errors в модели, если они меняют поведение формы. Разберите числовое значение при проверке, сохранив введённый текст.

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

Ошибочный ввод не должен отправляться, reset сбрасывает черновик и ошибки.

### Выход, охрана, решимость

Общую раскладку привяжите к ветке файловых маршрутов. Защиту данных сохраните на сервере и отдельно настройте отображение публичной и закрытой страницы.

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

Сравните прямой запрос без сессии, возврат после входа и 404.

### CDK Overlay и фокус

Замените конфигурацию слоя данными и фокусом сцены. Зависимости конкретного диалога передавайте через props или контекст.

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

Закройте Escape и верните фокус на кнопку открытия.

[Документация к примеру](/ru/libraries/layers/)

101 717 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/angular/angular)

## Сравнение с FFCrate

### Внедрение зависимостей

#### `Angular`

Angular использует иерархические инжекторы и providers для зависимостей приложения и компонентных деревьев.

[Документация](https://angular.dev/guide/di/hierarchical-dependency-injection)

#### FFCrate

Services создаёт типизированные области с override. Один интерфейс репозитория можно подменить тестовой реализацией и использовать на разных хостах.

[Документация FFCrate](/ru/guides/architecture/)

### Разметка и события

#### `Angular`

Шаблоны Angular связывают inputs, outputs и сигналы с DOM.

[Документация](https://angular.dev/guide/templates)

#### FFCrate

view! строит Node из проверяемых компилятором свойств. События проходят через один контракт Scene, который можно прогнать в Testkit.

[Документация FFCrate](/ru/libraries/macros/)

## Исходное поведение

Инвентаризируйте standalone-компоненты, зависимости в Injector, route guards, валидаторы и операторы RxJS для одного маршрута.

## Перенос представления

Шаблон и host listeners перенесите в view!, формам задайте типизированное состояние, а директивам — общие виджеты или функции. Для жизненного цикла используйте Scene или ComponentScene.

## Данные и хост

Rust-сервисы подключайте через Services::scope или аргументы. Для потоков опишите семантику cancel/merge и выдавайте снимки в сцену. Вынесите SSR-инъекции сервера из дерева.

## Сравнение двух версий

Проверьте два вложенных scope, уничтожение подписок, async-валидацию, охрану маршрута и семантический порядок клавиатуры.

[Документация](https://angular.dev/guide/di)

## Библиотеки и инструменты

- [драматург](/ru/migrate/angular/playwright/index.md)
- [Tailwind CSS](/ru/migrate/angular/tailwind/index.md)
- [Зойд](/ru/migrate/angular/zod/index.md)
- [RxJS](/ru/migrate/angular/rxjs/index.md)
- [Угловой материал / CDK](/ru/migrate/angular/angular-material/index.md)
- [NgRx](/ru/migrate/angular/ngrx/index.md)
- [ngx-translate](/ru/migrate/angular/ngx-translate/index.md)
- [Угловой маршрутизатор](/ru/migrate/angular/angular-router/index.md)
