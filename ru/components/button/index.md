# Button

Запустите действие кнопкой с текстом или иконкой. Показывайте загрузку во время выполнения.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/button/) · [Встроенный пример](/playground/embed/components/button/)

## JSX

```rust
use ffcrate::{ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let run = on_press(|e| enabled.set(e, false));
    view! {
        <Button key={run} action={run} label="Start exporting"
                variant={ButtonVariant::Primary} enabled={*enabled.get()}/>
    }
}
```

## Пример

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

## Методы

- `new` (`(u64, u64, impl Into<String>)`) — Ключ кнопки, ID действия Press и видимый текст.
- `variant` (`ButtonVariant`) — Цвет и визуальный вес действия.
- `size / shape` (`ButtonSize / ButtonShape`) — Плотность и форма. Доступны также Pill и Square.
- `enabled / loading` (`bool / bool`) — Доступность и ожидание завершения действия.
- `selected` (`bool`) — Текущее значение переключаемой команды.
- `leading / trailing` (`Node`) — Иконка перед подписью или после неё.
- `touch_target` (`bool`) — Увеличивает минимальную область нажатия.
- `align_content` (`Align`) — Горизонтальное положение текста и иконок внутри кнопки.

### Варианты

Выбирайте `Primary` для основного действия, `Secondary` или `Outline` для соседних кнопок, `Ghost` для действия с малым визуальным весом и `Danger` для удаления. Варианты используют роли активной темы.

### Размер и сенсорный ввод

Доступны размеры от `Xs` до `Xl` с высотой 22, 26, 32, 38 и 44 логических пикселя. Свойство `touch_target` увеличивает область до 48. Для кнопки на всю ширину используйте растянутую Column. Для фиксированной ширины задайте свойство `width` у тега Button.

### Состояния

`loading(true)` сохраняет текст и блокирует повторное нажатие до завершения операции. `enabled(false)` отключает действие и приглушает кнопку. Для команды-переключателя передавайте текущее состояние в `selected`.

### Иконки и клавиатура

Свойства `leading` и `trailing` ставят иконку перед текстом или после него. Для кнопки с одной иконкой передайте `icon={<Icon …/>}` и задайте доступное имя через `label`. В вебе и настольном приложении кнопку можно нажать клавишами Enter и Пробел.

[Rust API](/api/rust/ffcrate/struct.Button.html)
