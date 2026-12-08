# Раскладка и списки

Размещайте дочерние элементы через flex или grid. Для длинных списков используйте прокрутку и виртуализацию строк.

Платформы — macOS · Windows · Web.

Задайте направление, зазор и выравнивание на `View`. В сетке используйте фиксированные или долевые дорожки. Чтобы наложить элементы друг на друга, используйте стек.

`FlashList` и `VirtualRows` монтируют диапазон строк рядом с видимой областью. Дайте контейнеру прокрутки стабильный ключ, а строкам — ключи по записям.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Откройте Layout и сравните фиксированные и гибкие треки. В Lists есть прокрутка и виртуализация.

## JSX

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={8.0}>
            <Grid columns={columns} gap={6.0}>
                <Text text="Plan" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="1,200 items" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Rebuild grid"/>
        </Column>
    }
}
```

## Rust API

### Контейнеры

- [`Node::row`](/api/rust/ffcrate/struct.Node.html#method.row) — Располагает дочерние узлы по горизонтали.
- [`Node::column`](/api/rust/ffcrate/struct.Node.html#method.column) — Располагает дочерние узлы по вертикали.
- [`Node::grid`](/api/rust/ffcrate/struct.Node.html#method.grid) — Создаёт сетку с фиксированными и долевыми треками.
- [`Node::stack`](/api/rust/ffcrate/struct.Node.html#method.stack) — Накладывает дочерние элементы по порядку.

### Прокрутка и списки

- [`Node::scroll_view`](/api/rust/ffcrate/struct.Node.html#method.scroll_view) — Прокручивает дочернее дерево в ограниченной области.
- [`Node::flash_list`](/api/rust/ffcrate/struct.Node.html#method.flash_list) — Виртуализирует строки FlashItem.
- [`Node::virtual_rows`](/api/rust/ffcrate/struct.Node.html#method.virtual_rows) — Виртуализирует собственные узлы с заданной высотой строк.
- [`StickySidebar`](/api/rust/ffcrate/struct.StickySidebar.html) — Удерживает длинную панель в видимой части её контейнера.

### Типы

- [`Track`](/api/rust/ffcrate/enum.Track.html) — Задаёт трек в логических пикселях или долях свободного места.
- [`Align`](/api/rust/ffcrate/enum.Align.html) — Выбирает выравнивание по поперечной оси.
- [`FlashItem`](/api/rust/ffcrate/struct.FlashItem.html) — Хранит ID, текст и дополнительную подпись строки.

## Ограничения

- Задавайте ключ прокручиваемому узлу и ограничивайте его высоту. Для собственных виртуальных строк выбранная высота должна совпадать с их раскладкой.
