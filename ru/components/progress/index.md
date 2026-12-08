# Progress

Покажите выполненную долю или обозначьте работу, общий объём которой пока неизвестен.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/progress/) · [Встроенный пример](/playground/embed/components/progress/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, fraction: f32) -> Node {
    let id = cx.action("reading");
    view! { <Progress key={id} value={fraction} label="Reading the report"/> }
}
```

## Пример

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn progress(cx: &mut Scope<'_>) -> Node {
    let percent = use_state(|| 25_u32);
    let advance = on_press(|e| percent.update(e, |n| (n + 25).min(100)));
    view! {
        <Column gap={12.0}>
            <Progress key={18} value={*percent.get() as f32 / 100.0}
                      text={format!("{}%", percent.get())}/>
            <Button key={advance} action={advance} label="Added 25%"/>
        </Column>
    }
}
```

## Методы

- `value` (`f32`) — Конечные числа ограничиваются диапазоном 0…1.
- `size` (`ProgressSize`) — Высота 4, 8 или 12 логических пикселей.
- `text / label` (`impl Into<String>`) — Видимая подпись и отдельное доступное имя.
- `color / loading` (`ColorRole / bool`) — Роль цвета заливки и анимация полос.

### Известный объём

Передайте долю выполненной работы от 0 до 1. Например, для 60 из 100 записей используйте `value(0.6)`. В подписи уточните, какой процесс выполняется.

### Неизвестный объём

Оставьте значение пустым, пока сервер готовит результат и размер операции неизвестен. `loading(true)` добавляет полосы в заполненной части, когда доля уже известна.

[Rust API](/api/rust/ffcrate/struct.Progress.html)
