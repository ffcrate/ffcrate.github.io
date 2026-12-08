# DevTools

Откройте дерево смонтированных элементов, изменяйте поддерживаемые значения хуков и следите за отрисовкой, памятью и частотой обратных вызовов по потокам.

Платформы — macOS · Windows · Web.

В отладочной сборке выберите смонтированный узел, чтобы посмотреть слоты хуков и изменить поддерживаемые значения. Профайлер записывает время вычисления компонентов и изменения дерева.

График каждого потока показывает число завершённых вызовов дисплея или цикла событий в секунду. Память и число представлений смотрите в соседних счётчиках.

## Быстрый старт

Debug-профиль · из корня репозитория

```sh
FFCRATE_WEB_PROFILE=web-dev ./scripts/build-web-storybook.sh target/storybook-web-dev
./target/web-dev/ffcrate-web-storybook serve target/storybook-web-dev 127.0.0.1:4387
```

Откройте Counter и нажмите Inspect. В Components выберите CounterView, а в Profiler запишите изменение после нажатия.

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={9.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={8.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch}/>
        </Column>
    }
}
```

## Rust API

### Подключение и дерево

- [`Application::devtools`](/api/rust/ffcrate/desktop/struct.Application.html#method.devtools) — Подключает инспектор к debug-хосту.
- [`Inspector`](/api/rust/ffcrate/devtools/struct.Inspector.html) — Снимки дерева, состояния и вычислений.
- [`Scope::use_debug_value`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value) — Имя и значение для выбранного экземпляра.

### Потоки и измерения

- [`ThreadMonitor::probe`](/api/rust/ffcrate/devtools/struct.ThreadMonitor.html#method.probe) — Регистрирует управляемый приложением поток.
- [`ThreadProbe`](/api/rust/ffcrate/devtools/struct.ThreadProbe.html) — Собирает отклики цикла потока.
- [`FrameCounter`](/api/rust/ffcrate/devtools/struct.FrameCounter.html) — Собирает частоту выполнения callback.

## Ограничения

- Веб-панель измеряет requestAnimationFrame основного потока и зарегистрированные Web Workers. В нативном хосте собственные потоки видны после регистрации probe.
