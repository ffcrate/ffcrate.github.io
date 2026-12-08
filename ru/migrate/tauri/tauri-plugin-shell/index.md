# Таури Шелл / коляски → FFCrate

Библиотека · Нужен адаптер

828 634 загрузок npm · @tauri-apps/plugin-shell за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-shell)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Command.create, shell permissions` | типизированный allowlist и проверка payload |
| `Child, stdout events, kill` | ограниченные сообщения worker и stop |

## Как перенести

Инвентаризируйте команды и lifecycle sidecar. Для задач приложения выберите worklets, отдельный процесс оставьте у владельца хоста с типизированным allowlist протоколом.

### Команды и проверяемые параметры

Разрешённым операциям выдайте явные типы и аргументы. Выполнение sidecar оставьте за нативным приложенческим адаптером.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Что проверить**

Отправьте незнакомый метод и значение неправильного типа.

### Поток вывода, отмена и lifetime

Свяжите процесс с операцией и владельцем. Отдельно ограничьте размер вывода и способ завершения при закрытии окна.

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

Закройте окно в момент активного процесса и проверьте отсутствие позднего обновления.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте закрытие sidecar, тайм-аут, повторный запуск и отказ неожиданным аргументам.

## Что поддерживается в FFCrate

Общего plugin API команд и поставки sidecar, совместимого с Tauri, в FFCrate нет.

[Документация FFCrate](/ru/libraries/worklets/) · [Первоисточник](https://v2.tauri.app/plugin/shell/)
