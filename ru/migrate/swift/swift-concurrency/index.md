# Swift Concurrency — FFCrate

API и стандарты · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Task, TaskGroup, @MainActor` | команды и Worklet |
| `AsyncStream, withTaskCancellationHandler` | StoreSignal и поколение операции |

## Как перенести

Сопоставьте actor isolation и structured cancellation с владельцами Rust задач. Передавайте owned snapshots. UI mutating части направьте через события хоста.

### Task, MainActor и cancellation

Разделите вычисление и применение результата. В задачу передавайте нужные owned данные, результаты считывайте в области UI.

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

Отмените группу при уходе и откройте новый экземпляр.

[Документация к примеру](/ru/libraries/hooks/#api)

### AsyncSequence и поздние результаты

Организуйте поток снимков и правило завершения. Сделайте отмену транспорта отдельно от фильтрации поздних событий.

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

После отмены ответ не меняет состояние другого экрана.

## Проверка результата

Проверьте cancellation при закрытии родителя, concurrent requests и отсутствие фоновых обновлений уничтоженной сцены.

## Что поддерживается в FFCrate

Actors и TaskGroup Swift не исполняются в Rust. Семантику каждой задачи задаёт граница.

[Документация FFCrate](/ru/libraries/worklets/) · [Первоисточник](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
