# RadioGroup

Храните один выбранный вариант для группы и перемещайтесь между вариантами стрелками.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/radio-group/) · [Встроенный пример](/playground/embed/components/radio-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let night = use_state(|| false);
    let morning = on_press(|e| night.set(e, false));
    let evening = on_press(|e| night.set(e, true));
    view! {
        <RadioGroup key={cx.action("project")} label="Project">
            <Radio key={morning} action={morning} label="Morning." checked={!*night.get()}/>
            <Radio key={evening} action={evening} label="Nighttime" checked={*night.get()}/>
        </RadioGroup>
    }
}
```

## Пример

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn radio_group(cx: &mut Scope<'_>) -> Node {
    let downtime = use_state(|| false);
    let production = on_press(|e| downtime.set(e, false));
    let stoppage = on_press(|e| downtime.set(e, true));
    view! {
        <RadioGroup key={22} label="Indicator">
            <Radio key={production} action={production} label="Completed" checked={!*downtime.get()}/>
            <Radio key={stoppage} action={stoppage} label="Pending" checked={*downtime.get()}/>
        </RadioGroup>
    }
}
```

## Методы

- `new` (`(U64, text, Iterable<Radio>)`) — Ключ группы, имя и варианты в порядке навигации.
- `Radio::enabled` (`bool`) — Исключает выключенный вариант из клавиатурной навигации группы.

### Одна модель выбора

Определяйте `checked` каждого Radio сравнением с ID выбранного варианта. При нажатии запишите ID, чтобы индикаторы обновились одновременно.

### Клавиатура

В DOM группа занимает одну позицию в порядке Tab. Стрелки перемещают фокус и выбор по доступным вариантам. Дайте группе имя, например «Показатель».

[Rust API](/api/rust/ffcrate/struct.RadioGroup.html)
