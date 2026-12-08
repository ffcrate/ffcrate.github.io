# Раскрытие информации

Раскрывайте и сворачивайте секцию через подписанный переключатель.

Платформы — macOS, Windows, iOS, Android и веб.

[Storybook Контроль](/playground/components/disclosure/) · [Встроенный пример](/playground/embed/components/disclosure/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, content: Node) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="Additional filters" open={*open.get()}>
            {content}
        </Disclosure>
    }
}
```

## Пример

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

## Методы

- `new` (`u64, u64, u64, label, content`) — Ключи заголовка и панели, действие, заголовок и содержимое.
- `open` (`bool`) — Управляемое состояние раскрытия.
- `duration_ms` (`u32`) — Длительность раскрытия, закрытия и поворота.
- `enabled` (`bool`) — Управляет доступностью заголовка для действия.

### Раскрытие и поворот

Анимируются высота содержимого и один и тот же значок. Повторное нажатие меняет направление в текущем положении. При системном предпочтении уменьшенного движения переход завершается сразу.

### Состояние и фокус

Передавайте стабильные ключи заголовка и панели. Храните `open` в сцене или хуке. Во время закрытия состояние содержимого сохраняется, а его элементы перестают принимать фокус и действия.

### Аккордеон

Передайте несколько `Disclosure` в `Accordion`. Владелец состояния выбирает, открыта одна секция или несколько. Для вложенных панелей используйте отдельные ключи.

[Rust API](/api/rust/ffcrate/struct.Disclosure.html)
