# Добавьте поиск по каталогу

Храните запрос в состоянии экрана и фильтруйте каталог по запросу и настроению.

[Быстрый старт обзор](/ru/guides/start/index.md)

## Поиск по названию или исполнителю {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- search
```

Введите `current`, чтобы найти Glass Tide по имени исполнителя. Не стирая запрос, выберите `Focus`. Каталог покажет, что совпадений нет. Очистите запрос, и два микса Focus вернутся.

## Читайте и обновляйте запрос {#state}

Используйте короткие вызовы `use_state` и `on` в `#[component]`. Имя переменной `query` задаёт ключ состояния экрана. Поле показывает текущее значение. В обработчике `Change` сохраните введённый текст через `HookEvent`. При следующей отрисовке компонент прочитает этот текст и выбранное настроение, чтобы отфильтровать каталог.

```rust src/browse.rs
#[component]
fn search_field(cx: &mut Scope<'_>) -> (Node, String) {
    let query = use_state(String::new);
    let search = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let value = query.get().clone();
    let field = view! {
        <Input key={search} action={search} accessible_name="Search tracks"
            placeholder="Search tracks or artists" text={&value} background={PANEL}
            border={BORDER} color={PAPER} font_size={13.0} radius={10.0} />
    };
    (field, value)
}

pub(crate) fn dispatch(
    model: &mut Model,
    action: &Action,
    commands: &mut Vec<WindowCommand>,
    key: u64,
) -> bool {
    Scope::dispatch(model, action, commands, key, |cx| search_field(cx).0)
}
```

## Один ключ для интерфейса и обработчика {#scope}

Передайте один ключ области в `Scope::render` и `Scope::dispatch`. Тогда обработчик обновит тот же слот, из которого поле читает значение. В следующем уроке ключ будет браться из записи стека навигации. При открытии микса и возврате назад он сохранится.

Три записи можно фильтровать прямо при построении интерфейса. С большим каталогом сначала замерьте время фильтрации, а потом решите, нужен ли `use_memo`. [Состояние и последствия](/ru/guides/hooks/) · [Все хуки](/ru/libraries/hooks/#api)

## Добавьте поиск по описанию {#exercise}

Добавьте описание микса в `matching_tracks`. Введите `desert`. Relay at Dusk должен появиться, потому что это слово есть в его описании.
