# Производитель: FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Worker, WorkRequest, Constraints` | хостовый планировщик и Worklet для процесса |
| `enqueueUniqueWork, ExistingWorkPolicy, retry` | устойчивый ID, checkpoint и повтор |

## Как перенести

Выделите one-off/periodic, уникальность и constraints. Привяжите работу к задачам ОС, загрузки — к передаче ffcrate-transfer, повтор без побочных эффектов — к постоянному ID задачи.

### Выполнение и планирование

Оставьте выполнение с OS constraints на поддерживаемой платформе. Задачи активного процесса перенесите в явно отменяемую программу.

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

Сравните поведение при отключённой сети и остановленном процессе.

[Документация к примеру](/ru/libraries/hooks/#api)

### Уникальные задачи и повтор

Запишите политику KEEP/REPLACE и промежуточное состояние. Для I/O сохраняйте ID операции при повторе.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Что проверить**

Перезапустите после частичной обработки и проверьте идемпотентность.

## Проверка результата

Проверьте сеть, battery constraints, отложенный запуск и восстановление после смерти процесса.

## Что поддерживается в FFCrate

Цепочки и наблюдаемый WorkInfo нуждаются в прикладном владельце и хранилище.

[Документация FFCrate](/ru/libraries/worklets/) · [Первоисточник](https://developer.android.com/develop/background-work/background-tasks/persistent)
