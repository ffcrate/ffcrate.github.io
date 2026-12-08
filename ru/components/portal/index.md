# Portal

Перенесите смонтированное содержимое в слой того же окна. Стабильный GlobalId сохранит состояние.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/portal/) · [Встроенный пример](/playground/embed/components/portal/)

## JSX

```rust
use ffcrate::{GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, floating: bool, editor: Node) -> Node {
    let id = GlobalId::new(cx.action("editor"));
    let layer = floating.then(|| Layer::anchored(anchor, Placement::Below));
    view! { <Portal id={id} layer={layer}>{editor}</Portal> }
}
```

## Пример

```rust
use ffcrate::{Align, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn portal(cx: &mut Scope<'_>) -> Node {
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));
    view! {
        <Column align={Align::Center} gap={12.0}>
            <Button key={move_it} action={move_it} label="Moving the field"/>
            <Portal id={GlobalId::new(34)} layer={layer}>
                <Input key={33} width={205.0} placeholder="Blackness at transfer"/>
            </Portal>
        </Column>
    }
}
```

## Методы

- `new` (`(GlobalId, impl Into<Node>)`) — ID переносимого поддерева и содержимое.
- `layer` (`Layer`) — Вывод в слой с заданным размещением.
- `Layer::anchored / Layer::centered` (`(u64, Placement) / ()`) — Позиционирование относительно якоря или центра окна.

### Перенос существующего редактора

Введите черновик, перенесите его в слой и обратно. Сохраняйте тот же `GlobalId` и ключи внутри поддерева. Какая ветка сцены сейчас создаёт Portal, может меняться.

### Граница идентичности

Один `GlobalId` обозначает одно смонтированное поддерево в окне. Выберите одно место вывода на кадр. `Layer::anchored` связывает вынесенное содержимое с якорем, а `Layer::centered` размещает его в центре.

[Rust API](/api/rust/ffcrate/struct.Portal.html)
