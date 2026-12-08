# Radix Primitives — FFCrate

Библиотека · Частичное покрытие

19 779 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/radix-ui/primitives)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `open/onOpenChange, Portal, asChild` | `Dialog/Popover, Layer, GlobalId` |
| `FocusScope, onEscapeKeyDown, onPointerDownOutside` | команды фокуса, правила слоёв |

## Как перенести

Перенесите управляемое открытие, триггеры и контейнеры в Dialog/Popover/Tooltip и Layer/Portal. Составьте карту фокуса, вложенности и закрытия вне области.

### Контролируемое открытие и портал

Пусть состояние открытия принадлежит родителю. Вложение asChild замените явным триггером и идентификатором портала.

`layers.rs`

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

**Что проверить**

Перенесите редактор в портал и обратно, сохранив значение.

[Документация к примеру](/ru/libraries/layers/)

### Keyboard, FocusScope и DismissableLayer

Запишите порядок фокуса, блокировку фона и правила закрытия кликом снаружи для каждого слоя.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Что проверить**

Проверьте Escape, Tab, touch и возврат фокуса на исходный триггер.

[Документация к примеру](/ru/components/dialog/)

## Проверка результата

Проверьте Escape, возврат фокуса, перекрывающиеся слои, touch и перенос одного GlobalId в Portal.

## Что поддерживается в FFCrate

Паттерны составных частей FFCrate отличаются. DOM-атрибуты asChild и CSS-селекторы Radix нужно заменить.

[Документация FFCrate](/ru/libraries/layers/) · [Первоисточник](https://www.radix-ui.com/primitives/docs/overview/introduction)
