# Palette

Выберите оттенок из шкалы или семантическую роль, которая меняется вместе с темой.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/palette/) · [Встроенный пример](/playground/embed/components/palette/)

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! { <Column background_role={ColorRole::Surface} class="p-3 rounded-lg">
        <Text color_role={ColorRole::Positive} text="Task complete"/>
    </Column> }
}
```

## Пример

```rust
use ffcrate::{ColorRole, Node, Track, hooks::Scope, view};

fn palette(cx: &mut Scope<'_>) -> Node {
    let highlighted = match knob(cx, "palette", "tone") {
        "positive" => ColorRole::Positive,
        "danger" => ColorRole::Danger,
        _ => ColorRole::Accent,
    };
    let height = knob(cx, "palette", "scale").parse::<f32>().unwrap_or(36.0);
    let swatches = [
        (highlighted.name(), highlighted, ColorRole::OnAccent),
        ("Surface", ColorRole::Surface, ColorRole::Text),
        ("Control", ColorRole::Control, ColorRole::Text),
    ]
    .map(|(name, background, text)| {
        view! {
            <Text text={name} height={height} font_size={12.0} padding={8.0} radius={8.0}
                  background_role={background} color_role={text}/>
        }
    });
    view! {
        <Grid class="gap-2" columns={[Track::Fr(1.0); 3]}>{swatches}</Grid>
    }
}
```

## Методы

- `ColorRole::shade` (`Theme → (Hue, u16)`) — Показывает шкалу и ступень роли в выбранной теме.
- `ColorRole::resolve / Hue::color` (`Theme / u16 → Color`) — Возвращает цвет роли или постоянный оттенок шкалы.
- `Node::theme` (`Theme`) — Задаёт светлую или тёмную тему поддереву.

### Роли темы

Задавайте цвет кнопки и текста через роли, например `Accent` и `OnAccent`. При смене темы FFCrate подставляет нужные оттенки. В примере скопируйте роль или её текущий цвет.

### Фиксированный оттенок

`Hue::color` выбирает конкретную ступень шкалы. Используйте её для постоянного фирменного цвета. Статусы, нейтральный фон и обычный текст удобнее задавать через `ColorRole`.

[Rust API](/api/rust/ffcrate/enum.ColorRole.html)
