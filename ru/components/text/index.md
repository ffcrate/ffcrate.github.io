# Text

Выведите подпись, абзац или заголовок с нужным шрифтом и переносом строк.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/text/) · [Встроенный пример](/playground/embed/components/text/)

## JSX

```rust
use ffcrate::{Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, heading: &str) -> Node {
    view! { <Text semantic={Semantic::Heading(2)} font_size={22.0} bold={true} text={heading}/> }
}
```

## Пример

```rust
use ffcrate::{Node, hooks::Scope, view};

fn text(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column gap={7.0}>
            <Heading level={2} text="Project summary" font_size={22.0} bold/>
            <Text text="Recent updates and activity by project" wrap/>
        </Column>
    }
}
```

## Методы

- `text` (`impl Into<String>`) — Содержимое текста.
- `font / font_size / bold` (`String / f32 / bool`) — Гарнитура, размер и насыщенность.
- `wrap` (`bool`) — Разбивает текст на несколько строк по ширине узла.

### Типографика

Используйте `heading(level)` для заголовков документа и `label()` для обычного текста. `font_size`, `bold` и `color_role` управляют рисованием независимо от HTML-семантики.

### Длинные подписи

Включите `wrap(true)` и дайте родителю ограниченную ширину. Выберите смысловую роль цвета, чтобы подпись сохраняла нужный контраст при смене темы.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.label)
