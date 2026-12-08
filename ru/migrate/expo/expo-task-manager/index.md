# Expo TaskManager / BackgroundTask → FFCrate

Библиотека · Частичное покрытие

3 134 578 загрузок npm · expo-task-manager за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-task-manager)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `TaskManager.defineTask, BackgroundTask` | Worklet и хостовая регистрация |
| `task payload, unregisterTaskAsync` | журнал операций и идемпотентность |

## Как перенести

Задайте типы задач и регистрацию при старте процесса. Для периодической работы используйте ОС, для скачивания при suspension — OS handoff ffcrate-transfer, для задач процесса — worklets.

### Регистрация и выполнение

Вычисление внутри процесса зарегистрируйте под ID. Периодическое пробуждение планирует ОС по ограниченным правилам, сохраните его за платформенным адаптером.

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

Различайте паузу процесса, закрытие экрана и завершение приложения.

[Документация к примеру](/ru/libraries/hooks/#api)

### Отложенные данные и восстановление

Записывайте версию, ID и checkpoint задачи до передачи в ОС. При повторном запуске восстановите только актуальные записи.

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

Перезапустите во время операции и убедитесь в отсутствии двойной записи.

## Проверка результата

Проверьте повтор, отмену, reboot или restart, фоновый запуск и отладку на реальном устройстве.

## Что поддерживается в FFCrate

Решение о запуске принимает ОС. Нет универсальной гарантии интервала или работы после принудительного завершения.

[Документация FFCrate](/ru/libraries/worklets/) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/background-task/)
