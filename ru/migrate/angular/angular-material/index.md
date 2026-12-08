# Угловой материал / CDK → FFCrate

Библиотека · Частичное покрытие

25 053 звёзд GitHub · Material and CDK на 2026-12-04. [Источник показателя](https://github.com/angular/components)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `MatFormField, MatSelect, MatTable` | `Field, Select, ffcrate-table` |
| `Overlay, FocusMonitor, MatDialog` | Popup/Popover, Dialog и команды фокуса |

## Как перенести

Переопишите form fields, overlay/portal, menu, tab и virtual scrolling. Для CDK table и DragDrop проверьте ffcrate-table и ffcrate-dnd. Выделите токены и плотность в слой темы.

### Form field, select и таблица

Перенесите label, hint, фильтр и выбор. Для таблицы задайте модель колонок и типы отдельно.

`select.rs`

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

**Что проверить**

Выберите опцию с клавиатуры и проверьте описание ошибки.

[Документация к примеру](/ru/components/select/)

### CDK Overlay, а11y и фокус

Замените portal outlet границей слоя и фокусом. Согласуйте Escape, backdrop и возврат в триггер.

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

Проверьте Tab, Escape и два вложенных слоя.

[Документация к примеру](/ru/components/dialog/)

## Проверка результата

Проверьте фокус и Escape в overlay, label/error связки, перетаскивание и валидацию при сохранённом состоянии.

## Что поддерживается в FFCrate

В CDK есть headless primitives со своей спецификой. Каждую сложную комбинацию переносите как отдельную историю.

[Документация FFCrate](/ru/libraries/layers/) · [Первоисточник](https://material.angular.dev/)
