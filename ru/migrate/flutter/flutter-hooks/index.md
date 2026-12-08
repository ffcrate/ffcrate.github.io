# FFCrate - Flutter_hooks

Библиотека · Частичное покрытие

3 327 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/rrousselGit/flutter_hooks)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `HookWidget, useState, useMemoized` | `Scope, use_state, use_memo` |
| `useEffect, useTextEditingController` | use_effect, ElementRef и cleanup |

## Как перенести

Перенесите useState/useMemoized/useEffect/useRef по назначению. AnimationController, ScrollController и focus owner замените платформенными интерфейсами FFCrate.

### HookWidget, useState и useMemoized

Замените хранение по порядку вызовов именованными слотами. В зависимости включите все меняющиеся входы.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Что проверить**

Добавьте новый визуальный узел и проверьте старое состояние.

[Документация к примеру](/ru/libraries/hooks/#api)

### useEffect, контроллер и dispose

Контроллер ввода разделите на значение поля и императивные команды хоста. Очистку внешней подписки привяжите к effect.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Что проверить**

Проверьте фокус и отсутствие подписки после ухода.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте последовательность эффектов, cleanup и использование ref после размонтирования.

## Что поддерживается в FFCrate

Совместимости с Dart hooks и готовыми controller hooks нет.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://pub.dev/packages/flutter_hooks)
