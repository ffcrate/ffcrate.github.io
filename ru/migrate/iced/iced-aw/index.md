# Iced_aw (недоступная ссылка) FFCrate

Библиотека · Частичное покрытие

694 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/iced-rs/iced_aw)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Modal, FloatingElement, ContextMenu` | `Dialog, Popup, Portal` |
| `NumberInput, SelectionList, Tabs` | Field, Select, модель вкладок |

## Как перенести

Разберите используемые tabs, date picker и card. Сопоставьте параметры и события с компонентами FFCrate, а общие варианты оформления — с семантическими ролями.

### Модальные и раскрывающиеся элементы

Сведите видимость, anchor и закрытие к явной модели. При переносе редактора сохраните GlobalId.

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

Откройте поверх другой панели и проверьте возврат фокуса.

[Документация к примеру](/ru/components/dialog/)

### NumberInput, SelectionList и Tabs

Перенесите границы числа, шаг и начальное состояние. Переключение вкладок оформите как действие отдельной области.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Что проверить**

Введите значение вне допустимого диапазона и вернитесь к прежней вкладке.

## Проверка результата

Проверьте направление Tab, размер полей, выбор даты стрелками и закрытие модального слоя.

## Что поддерживается в FFCrate

Состав виджетов и параметры отличаются. Проверяйте нужные варианты отдельно.

[Документация FFCrate](/ru/libraries/controls/) · [Первоисточник](https://github.com/iced-rs/iced_aw)
