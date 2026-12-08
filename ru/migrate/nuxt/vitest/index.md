# Скриншоты из игры FFCrate

Инструмент · Нужен адаптер

17 633 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/vitest-dev/vitest)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `test, expect, vi.mock` | Cargo tests, trait и тестовая реализация |
| `jsdom, fake timers, render` | FFCrate Testkit и время сцены |

## Как перенести

Тесты поведения перенесите в Rust unit tests и тесты сцены с ffcrate-testkit. Сохраните fixture, контролируемые часы и исходный порядок последовательности действий.

### Чистые тесты и зависимости

Перепишите тесты бизнес-правил на Rust. Подменяйте внешний источник явным trait, сохраняя исходные входы и ответы.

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

Одинаковые fixtures должны дать те же результаты и ошибки.

[Документация к примеру](/ru/libraries/hooks/#api)

### DOM, таймеры и UI-эффекты

Для UI отделите сцены от сети. Браузерные части продолжайте проверять E2E, а Rust-сцену запускайте с контролируемым временем.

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

Сравните нажатие, переход и ожидание без ручных задержек.

## Проверка результата

Сравните результаты тестов в обеих версиях и проверьте снимок на одном размере и наборе шрифтов.

## Что поддерживается в FFCrate

Fake timers и JS mock API заменяются подставными Rust-сервисами. Браузерное E2E вынесите отдельно.

[Документация FFCrate](/ru/api/#ffcrate-testkit) · [Первоисточник](https://vitest.dev/guide/)
