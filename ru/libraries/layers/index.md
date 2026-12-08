# Всплывающие слои

Привяжите подсказку или всплывающее окно к элементу, откройте модальный диалог или переместите уже смонтированный компонент в портал.

Платформы — macOS · Windows · Web.

Всплывающий слой выбирает позицию относительно привязанного элемента и границ окна. Модальное окно удерживает Tab внутри и возвращает фокус при закрытии.

Используйте стабильный `GlobalId` для переноса смонтированного содержимого в том же окне. `Scope::render_retained` повторно использует построенное поддерево при равных входных данных.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

В Layers наберите черновик, нажмите Move editor и проверьте, что текст и счётчик сохранились.

## JSX

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={8.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Inline / portal"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Rust API

### Оверлеи

- [`Dialog`](/api/rust/ffcrate/struct.Dialog.html) — Модальный слой с ограничением фокуса.
- [`Popup`](/api/rust/ffcrate/struct.Popup.html) — Всплывающий слой рядом с якорем.
- [`Popover`](/api/rust/ffcrate/struct.Popover.html) — Привязанная панель с заголовком.
- [`Tooltip`](/api/rust/ffcrate/struct.Tooltip.html) — Подсказка при фокусе или наведении.

### Перенос и размещение

- [`Portal`](/api/rust/ffcrate/struct.Portal.html) — Монтирует узел в дереве или в отдельном слое.
- [`GlobalId`](/api/rust/ffcrate/struct.GlobalId.html) — Идентичность компонента между родителями одного окна.
- [`Placement`](/api/rust/ffcrate/enum.Placement.html) — Предпочтительное положение панели относительно якоря.
- [`Scope::render_retained`](/api/rust/ffcrate/hooks/struct.Scope.html#method.render_retained) — Сохраняет вычисленный вид при подходящих входах.

## Ограничения

- Один GlobalId соответствует одному активному экземпляру в окне. При переносе сохраняйте тип узла и явные ключи.
