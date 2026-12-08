# Ядро FFCrate

Постройте сцену из состояния, обработайте действия и отрисуйте дерево на нативном Canvas или в DOM браузера.

Платформы — macOS · Windows · Web.

`Scene::view` строит дерево из модели. Хост передаёт ввод в `Scene::update`, выполняет команды окна и отрисовывает следующее дерево.

Сохраняйте ключи узлов, чтобы сохранить фокус, прокрутку и состояние редактора. Ядро поддерживает `no_std` с `alloc`. Для платы потребуется хост ввода и отрисовки.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate --example counter
```

В открывшемся окне нажмите Increment. Значение меняется в сцене, и хост отображает новое дерево.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! {
        <Column gap={12.0}>
            <Text font_size={20.0} bold={true} text={format!("Completed tasks: {count}")}/>
            <Button key={advance} action={advance} label="Complete task"/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! { <Button key={advance} action={advance} label={format!("Add item · {count}")}/> }
}
```

## Rust API

### Сцена и состояние

- [`Scene`](/api/rust/ffcrate/trait.Scene.html) — Строит дерево, применяет действия и получает события жизненного цикла.
- [`Model`](/api/rust/ffcrate/struct.Model.html) — Хранит значения и состояние смонтированных компонентов.
- [`View`](/api/rust/ffcrate/struct.View.html) — Определяет окно и маршрут, для которых строится дерево.
- [`Action`](/api/rust/ffcrate/struct.Action.html) — Доставляет тип события, ключ цели, значение и координаты.

### Узлы и отрисовка

- [`Node`](/api/rust/ffcrate/struct.Node.html) — Узел текста, контейнера или интерактивного элемента.
- [`Ui`](/api/rust/ffcrate/struct.Ui.html) — Измеряет дерево, обрабатывает ввод и рисует через Canvas.
- [`Canvas`](/api/rust/ffcrate/trait.Canvas.html) — Контракт отрисовки, который реализует хост.

## Ограничения

- При своих ключах выбирайте уникальные значения внутри окна. Ключ и идентификатор действия имеют разные назначения.
