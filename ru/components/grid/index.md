# Grid

Разместите содержимое в сетке с фиксированными и долевыми колонками.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/grid/) · [Встроенный пример](/playground/embed/components/grid/)

## JSX

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, cells: Vec<Node>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>{cells}</Grid>
    }
}
```

## Пример

```rust
use ffcrate::{Node, Track, hooks::Scope, view};

fn grid(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>
            <Text text="Plan"/>
            <Text text="90 items"/>
            <Text text="Facts"/>
            <Text text="87 items"/>
        </Grid>
    }
}
```

## Методы

- `columns` (`Iterable<Track>`) — Задаёт размеры и число колонок.
- `Track::Pixels / Track::Fr` (`f32`) — Размер в логических пикселях или доля остатка ширины.
- `gap` (`f32`) — Промежуток между ячейками и строками.

### Фиксированные и долевые колонки

Выделите фиксированную ширину под номер линии и отдайте остальное описанию. Треки `Fr(1.0)` и `Fr(2.0)` делят остаток в пропорции один к двум.

### Высота строки

Дочерние узлы заполняют ячейки по порядку. Нативный рендерер использует высоту самого высокого содержимого в строке. Для записей с сортировкой и заголовками используйте Table.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.grid)
