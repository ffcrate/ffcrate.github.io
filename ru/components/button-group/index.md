# ButtonGroup

Объедините соседние кнопки визуально. Каждая сохраняет своё действие.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/button-group/) · [Встроенный пример](/playground/embed/components/button-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, previous: u64, next: u64) -> Node {
    view! {
        <ButtonGroup>
            <Button key={previous} action={previous} label="Back to"/>
            <Button key={next} action={next} label="Next."/>
        </ButtonGroup>
    }
}
```

## Пример

```rust
use ffcrate::{Align, BuiltinIcon, Node, component, hooks::Scope, view};

#[component]
fn button_group(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 2_i32);
    let down = on_press(|e| count.update(e, |n| (n - 1).max(0)));
    let up = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <ButtonGroup>
                <Button key={down} action={down} label="Decrease" icon={BuiltinIcon::Minus}/>
                <Button key={up} action={up} label="Increase" icon={BuiltinIcon::Plus}/>
            </ButtonGroup>
            <Text text={format!("Instances: {}", count.get())}/>
        </Column>
    }
}
```

## Методы

- `new` (`Iterable<Button>`) — Кнопки в визуальном порядке группы.
- `Button::selected` (`bool`) — Отмечает активную кнопку, когда группа управляет режимом.

### Связанные действия

Группа размещает кнопки в один ряд с минимальным зазором и прямыми углами. Подходит для перехода между записями или совместно расположенных инструментов.

### Ключи и действия

Каждой кнопке задайте уникальный ключ и собственный ID действия. Храните состояние выбора в модели и передавайте `selected` конкретной кнопке. Для взаимоисключающего выбора с общей клавиатурной навигацией используйте RadioGroup.

[Rust API](/api/rust/ffcrate/struct.ButtonGroup.html)
