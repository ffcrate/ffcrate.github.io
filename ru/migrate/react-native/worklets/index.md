# React Native Worklets — FFCrate

Библиотека · Частичное покрытие

14 081 926 загрузок npm · react-native-worklets за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/react-native-worklets)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `createWorkletRuntime, scheduleOnRuntime` | зарегистрированная программа и Worklet |
| `scheduleOnRN, runtime lifecycle` | on_worklet и ID операции |

## Как перенести

Перепишите тело worklet в детерминированную функцию с принадлежащими потоку данными. Передавайте копируемые сообщения и отдельно определите отмену, закрытие и событие завершения.

### Функции, worker и payload

Перепишите вычисление как функцию над переносимыми значениями. Идентификатор программы задаётся в регистрации хоста.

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

Запустите из двух экземпляров и проверьте соответствие событий нужному ключу.

[Документация к примеру](/ru/libraries/hooks/#api)

### Завершение, прогресс и отмена

Обработайте progress/success/failed/cancelled. После закрытия экрана отвергайте поздние ответы по ID запуска.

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

Создайте второй запуск и доставьте первый результат последним.

## Проверка результата

Отмените долгую задачу, закройте экран до ответа и проверьте, что следующий запуск использует новый идентификатор.

## Что поддерживается в FFCrate

Набор потоков и разделяемые значения зависят от хоста. Код JS и захваченные объекты не импортируются.

[Документация FFCrate](/ru/libraries/worklets/) · [Первоисточник](https://docs.swmansion.com/react-native-worklets/)
