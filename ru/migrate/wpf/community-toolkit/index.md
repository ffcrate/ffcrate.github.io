# CommunityToolkit.Mvvm / Мауи → FFCrate

Библиотека · Нужен адаптер

3 777 звёзд GitHub · CommunityToolkit.Mvvm на 2026-12-04. [Источник показателя](https://github.com/CommunityToolkit/dotnet)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ObservableObject, RelayCommand` | типизированный reduce и enabled |
| `WeakReferenceMessenger, ObservableValidator` | снимок, scope и явная очистка |

## Как перенести

Инвентаризируйте RelayCommand, ObservableProperty, messenger, behaviors и платформенные extensions. Команды перенесите в Action, свойства — в typed state, а подписки — в хуки с очисткой.

### ObservableObject и команды

Сгенерированный setter выразите Rust-операцией, CanExecute вычислите из модели. Команду вызовите по ID действия.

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

Проверьте действие до и после изменения условия.

### Messenger, validation и DI

Разведите события шины и persisted snapshot. Ошибки формы положите рядом с полями и сбрасывайте при редактировании.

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

Закройте получателя события и повторите публикацию.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте CanExecute, отмену async command, lifecycle подписок и сохранение focus после перехода.

## Что поддерживается в FFCrate

Генераторы и XAML behavior toolkit не запускаются внутри Rust.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/)
