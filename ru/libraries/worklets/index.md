# Потоки и задачи

Запускайте задачи на именованных фоновых воркерах и передавайте сцене прогресс, результат или отмену.

Платформы — macOS · Windows · Web.

Зарегистрируйте программу в хосте и запустите её из обработчика. Прогресс или результат придёт в сцену как действие.

Настольный хост выполняет фоновую работу в нативных потоках. Веб-Storybook запускает Wasm в Web Worker. DevTools показывает зарегистрированные циклы.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

В Thread load запустите два потока. Переключайте элементы UI, пока в сцену приходит прогресс.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={10.0}>
            <Text text={status} wrap={true}/>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={6.0}>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
            <Text text={status} wrap={true}/>
        </Column>
    }
}
```

## Rust API

### Со стороны сцены

- [`Scope::use_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet) — Привязывает именованный поток к экземпляру компонента.
- [`Worklet`](/api/rust/ffcrate/hooks/struct.Worklet.html) — Посылает команды запуска, отмены и остановки.
- [`WorkletCommand`](/api/rust/ffcrate/enum.WorkletCommand.html) — Протокол команд между сценой и хостом.
- [`Scope::on_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet) — Обрабатывает события хоста в контексте компонента.

### Хост и фоновые задачи

- [`Application::worklet`](/api/rust/ffcrate/desktop/struct.Application.html#method.worklet) — Регистрирует обработчик с ID программы.
- [`WorkletContext`](/api/rust/ffcrate/desktop/struct.WorkletContext.html) — Передаёт прогресс и предоставляет сигнал отмены.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) — Настраивает периодическую фоновую работу хоста.

## Ограничения

- Работа в хосте кооперативная. Обработчик должен проверять сигнал отмены и завершаться между порциями. Веб-история запускает свои программы в Web Workers.
