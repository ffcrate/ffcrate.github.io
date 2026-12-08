# JavaFX / OpenJFX → FFCrate

UI-тулкит · Частичное покрытие

3 315 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/openjdk/jfx)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `FXMLLoader, @FXML, ObservableValue` | `View, Node, Scope` |
| `Platform.runLater, Task, Service` | Worklet, действие и прогресс |

## Как перенести

FXML-контроллер превратите в Scene, properties/bindings — в вычисляемые значения и события, ObservableList — в keyed rows. Выделите CSS JavaFX и сценовые transitions.

### FXML, binding и контролы

Извлеките состояние из FXML controller. Обязательные свойства и дочерний контент передавайте в функцию экрана.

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

Проверьте режим без дочернего элемента и заполненный вариант.

### Поток UI и асинхронный Task

Расчёт идёт вне сцены. Прогресс и результат применяются в UI обработчике, отмена принадлежит экземпляру операции.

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

Проверьте ввод во время тяжёлой операции и закрытие окна.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте изначальный focus owner, расчёт размеров, Stage modal и порядок событий при редактировании.

## Что поддерживается в FFCrate

FXML загрузчик и JavaFX scene graph не входят в FFCrate.

[Документация FFCrate](/ru/libraries/core/) · [Первоисточник](https://openjfx.io/openjfx-docs/)
